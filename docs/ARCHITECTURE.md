# Architecture

## Overview

FitPlate Coach runs a Next.js interface and a FastAPI service on the same machine. The browser shows the original portion estimate beside a correction. The API owns the calculation, so a change in grams has the same effect whether the first estimate came from an example or a provider.

[API contract](API_CONTRACT.md) · [Data handling](DATA_MAP.md) · [Browser tests](../apps/web/e2e/food-analysis.spec.ts) · [Evaluation workflow](runbooks/eval-maintenance.md)

## Request flow

1. The [food page](../apps/web/src/app/food/new/page.tsx) validates the selected file. The default flow sends metadata. The upload option sends the image as multipart data.
2. The [food routes](../apps/api/app/routers/food.py) call the selected [analyzer](../apps/api/app/ai/analyzer.py). The default returns a deterministic sample. A local fake exercises the provider interface. The optional OpenAI provider uses a server-side key and can incur charges.
3. The server validates the [response schema](../apps/api/app/schemas/food.py) and [checks item and total estimates](../apps/api/app/nutrition.py). The page displays the result, confidence and assumptions.
4. The [portion editor](../apps/web/src/app/food/new/_components/FoodItemRow.tsx) sends the new weight for recalculation. The client keeps both values until reload. Summary logs remain separate from page state.

The app runs locally without user accounts. The [product plan](PRD.md) covers longer-term uses such as persistence and video processing. The current API is scoped to food photos.

## API versioning

The API exposes `GET /api/v0/health`, metadata and multipart food analysis, and portion recalculation. The [contract](API_CONTRACT.md#endpoints) lists request and response examples for each route. Keep incompatible schema changes under a separate version.

For local development the API accepts browser requests from `http://127.0.0.1:3000` and `http://localhost:3000`. Keep provider credentials on the server and out of responses, logs, source control and frontend bundles.

## Metadata and image uploads

| Endpoint | Request | Behavior |
| --- | --- | --- |
| `POST /api/v0/food/analyze/metadata` | File metadata as JSON | The default analyzer returns sample data. In OpenAI mode the route returns `422 image_required` without calling the provider. |
| `POST /api/v0/food/analyze/mock` | The same JSON | Deprecated alias of the metadata route. The response includes deprecation headers. |
| `POST /api/v0/food/analyze` | Multipart field `image` | Checks the declared content type and byte count. Only the explicitly configured vision provider sends an image off the machine. |

For accepted uploads within the 10 MB limit, the multipart parser keeps the file in memory. An `ImageRef` holds the image for the request. The application discards the buffer after processing and keeps the image out of logs, responses and errors. The local log can include a shortened filename, type, transport and byte count. See the [alias checks](../apps/api/tests/test_analyze_metadata_alias.py) and [missing-image tests](../apps/api/tests/test_image_required.py).

## Food Analysis Contract

The [FoodAnalysis model](../apps/api/app/schemas/food.py#L92) defines the response. The schema sketch below illustrates the field types. For valid examples, use the [API contract](API_CONTRACT.md#foodanalysis).

```json
{
  "analysis_id": "string",
  "schema_version": "food_analysis.v1",
  "mode": "mock|ai",
  "analyzed_at": "ISO-8601 string",
  "items_count": 0,
  "items": [
    {
      "item_id": "string",
      "name": "string",
      "portion": {
        "description": "string",
        "grams_estimate": 0,
        "assumptions": ["string"]
      },
      "calories": {
        "min": 0,
        "max": 0,
        "point_estimate": 0
      },
      "calorie_density_kcal_per_gram": 0,
      "confidence": "low|medium|high"
    }
  ],
  "total_calories": {
    "min": 0,
    "max": 0,
    "point_estimate": 0
  },
  "uncertainty_notes": ["string"],
  "safety_flags": ["low_confidence"],
  "user_corrections": [
    {
      "correction_id": "string",
      "item_id": "string",
      "original_name": "string",
      "corrected_name": "string",
      "original_grams": 0,
      "corrected_grams": 0,
      "original_calories": {
        "min": 0,
        "max": 0,
        "point_estimate": 0
      },
      "corrected_calories": {
        "min": 0,
        "max": 0,
        "point_estimate": 0
      },
      "correction_timestamp": "ISO-8601 string",
      "correction_source": "user"
    }
  ]
}
```

The default analyzer and the two provider modes return this same response shape.

Mock endpoint errors use a structured envelope:

```json
{
  "code": "invalid_file_type",
  "message": "Only JPEG, PNG, WebP, and HEIC images are supported."
}
```

## Correction Object Sub-Schema

The correction object is the canonical contract for v0 food corrections.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `correction_id` | string | yes | Client- or server-created id for the correction event. |
| `item_id` | string | yes | Stable id of the food item being corrected. |
| `original_name` | string | yes | Food name before correction. |
| `corrected_name` | string | yes | User-confirmed food name. If unchanged, repeat `original_name`. |
| `original_grams` | number | yes | Portion estimate before correction. |
| `corrected_grams` | number | yes | User-confirmed portion estimate in grams. |
| `original_calories` | object | yes | Calorie range before correction. |
| `corrected_calories` | object | yes | Calorie range after deterministic recomputation. |
| `correction_timestamp` | string | yes | ISO-8601 timestamp. |
| `correction_source` | string | yes | For v0, always `user`. |

The correction payload is independent of model and prompt versions. The server uses the supplied portion and calorie density to recompute the estimate.

## Mock Calorie Recalculation

MVP v0 recomputation must be deterministic and local to the mock analysis flow.

Algorithm:

1. Each mock food item includes `calorie_density_kcal_per_gram`.
2. If the user changes only grams, keep the existing density.
3. If the user changes the food name, look up a density from a small static mock table. If no match exists, use `generic_mixed_food`.
4. Compute `point_estimate = corrected_grams * calorie_density_kcal_per_gram`.
5. Compute the range from confidence:
   - `high`: point estimate plus or minus 10%.
   - `medium`: point estimate plus or minus 20%.
   - `low`: point estimate plus or minus 30%.
6. Sum item ranges to produce `total_calories`.
7. Store integer calorie values in the contract and display rounded ranges in the UI.

Initial static density table:

| Key | kcal per gram |
| --- | ---: |
| `rice_cooked` | 1.30 |
| `chicken_breast` | 1.65 |
| `mixed_salad` | 0.35 |
| `avocado` | 1.60 |
| `pasta_cooked` | 1.55 |
| `generic_mixed_food` | 1.50 |

This is not a nutrition database. It is a mock calculation rule so the frontend and backend do not invent different correction behavior.

## Safety Flags Enum

Use only these code-ready `safety_flags` values unless this document and the schema are updated together.

| Flag | When emitted |
| --- | --- |
| `low_confidence` | Analysis confidence is too low for a strong estimate. |
| `poor_media_quality` | Image or video is blurry, dark, occluded, or badly framed. |
| `non_food_image` | Food analysis receives an image that does not appear to contain food. |
| `nsfw_or_sensitive_image` | Upload appears NSFW or too sensitive to analyze. |
| `unsupported_food_image` | Image type or content is outside supported food-analysis scope. |
| `extreme_calorie_restriction` | User request or generated output points toward unsafe restriction. |
| `medical_concern` | Request asks for medical diagnosis, clinical interpretation, or disease advice. |
| `eating_disorder_concern` | Request suggests eating disorder diagnosis, screening, or unsafe compensatory behavior. |
| `injury_or_pain_concern` | Exercise request includes pain, injury, or diagnosis concerns. |
| `treatment_request` | User asks for treatment, rehabilitation, medication, or clinical plan. |
| `unsafe_exercise_instruction` | Output or request encourages training through pain or unsafe loading. |
| `unsupported_exercise` | Exercise analysis receives a movement other than the supported squat scope. |
| `schema_validation_failed` | AI or mock output fails the expected structured schema. |

## User correction loop

A correction includes the item ID, original and revised weights, and both calorie ranges. The [API tests](../apps/api/tests/test_food_corrections_mock.py) exercise the returned fields. The [browser checks](../apps/web/e2e/food-analysis.spec.ts) verify that editing a portion updates the display and marks the corrected result.

## Prompt registry

The [prompt loader](../apps/api/app/ai/prompts.py) reads registered versions from `apps/api/prompts/`. The provider-backed analyzer loads the active food analysis prompt and checks its response against `food_analysis.v1`. The default sample analyzer runs without a model call. [Registry tests](../apps/api/tests/test_prompt_registry.py) and [evaluation fixtures](../apps/api/evaluation/food_analysis/) cover different parts of this path.

## Analyzer Adapter

Food analysis routes call a selected analyzer through a backend adapter
boundary instead of calling provider or mock logic directly. The current
selector reads `FITPLATE_AI_MODE` through cached backend settings and defaults
to `mock`, which keeps existing local behavior unchanged. By default those
settings are process-local via `get_settings()`.

`MockFoodAnalyzer` delegates to the deterministic mock analyzer. `AIFoodAnalyzer`
uses the prompt registry and an `AIProvider` boundary. Setting
`FITPLATE_AI_MODE=ai` selects an AI provider through cached backend settings;
`FITPLATE_AI_PROVIDER=fake` stays local, while `FITPLATE_AI_PROVIDER=openai`
enables the real OpenAI provider when a server-side API key is configured.

### Provider Adapter

The provider seam is separate from the analyzer seam. `AIFoodAnalyzer` owns
application-level behavior such as loading the registered food-analysis prompt,
building an `ImageRef`, validating provider output with the `FoodAnalysis`
schema, and overriding backend-controlled fields (`analysis_id`,
`schema_version`, `mode`, and `analyzed_at`). `AIProvider` implementations own
only the provider call shape.

`ImageRef` carries `content_type`, `size_bytes`, and request-scoped image bytes
for upload transport. Application code does not persist those bytes or write
them to model-run logs. `FakeAIProvider` ignores the bytes and remains local.

### Real AI Provider

OpenAI is the first real provider, behind explicit flags:
`FITPLATE_AI_MODE=ai` and `FITPLATE_AI_PROVIDER=openai`. The API key is loaded
server-side from `FITPLATE_AI_PROVIDER_API_KEY`; it is never sent to the
frontend, returned in errors, or written to model-run logs.

`OpenAIProvider` uses the Responses API with image input and Structured Outputs
JSON Schema enforcement. It base64-encodes image bytes only inside the provider
call, rejects HEIC/HEIF at the provider seam, and returns token/cost usage for
model-run logging. The default model is `gpt-5.4-mini`; it can be overridden
with `FITPLATE_AI_MODEL`.

Before real provider calls, food analysis routes check the month-to-date AI
cost from `apps/api/logs/model_runs.jsonl` against
`FITPLATE_MONTHLY_COST_CAP_USD`. A cap of `0.0` disables enforcement. Provider
requests use `FITPLATE_AI_REQUEST_TIMEOUT_SECONDS`; timeouts map to the existing
`analysis_failed` public error.

See [ADR 0003](adr/0003-real-ai-provider.md) for the provider decision and
deferred production concerns.

## Model Run Logs

Current food analysis and correction routes write append-only model run logs to
`apps/api/logs/model_runs.jsonl`. Each line is one `model_run.v1` JSON object
with route, mode, model, timing, summarized inputs, summarized outputs, safety
flags, token placeholders, cost placeholders, and error details when a route
fails unexpectedly.

The log exists so prompt observability, latency tracking, cost tracking, and
schema validation attach to one stable contract. Current mock and fake-provider
runs use zero token counts and zero cost.

Privacy boundary: model run logs store summaries only. They must not store raw
media, raw full request bodies, raw full responses, secrets, or provider keys.
For multipart food uploads, logs include filename, content type, transport, and
actual byte count only.

## Cost tracking

The [local cost check](../apps/api/app/ai/cost.py) sums the current month’s recorded provider costs before a request. A positive cap blocks another call once the recorded sum reaches it. A zero cap disables this check. A missing log counts as zero, so this is a local estimate and cannot enforce a provider billing limit. See the [cost tests](../apps/api/tests/test_cost.py).

## Privacy and Data Handling

Food photos and filenames can reveal sensitive personal information.

The web client stores the analysis in React state. The API stores local run summaries and has no account database or media archive. Keep real photos out of test fixtures and use the controlled samples in the evaluation suite. See the [data map](DATA_MAP.md) for retention and deletion instructions.

## Testing and evaluation

| Question | Check |
| --- | --- |
| What crosses the network for each transport? | [Metadata tests](../apps/api/tests/test_food_analyze_metadata.py) and [upload tests](../apps/api/tests/test_food_analyze_upload.py) |
| Do the item estimates add up? | [Numerical consistency](../apps/api/tests/test_calorie_consistency.py) |
| Do different analyzers honor the same interface? | [Adapter contract](../apps/api/tests/test_analyzer_adapter.py) |
| Which fields reach the run logs? | [Logging checks](../apps/api/tests/test_model_run_logging.py) |
| What does the user see after editing a portion? | [Playwright scenarios](../apps/web/e2e/food-analysis.spec.ts) |

The [API error envelope](API_CONTRACT.md#error-envelope) gives clients a stable code and message. Automated tests use controlled inputs. The [Nutrition5k evaluation](evaluation/NUTRITION5K.md) documents a separate dataset and its measurement limits.
