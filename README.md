# Video Generation Agent

A notebook demonstrating a multi-tool video production agent that plans scenes, generates reference images, animates them into 8-second clips with narration, and self-evaluates the output.

## Stack

- Google Gemini (`gemini-3.1-pro-preview`) for planning and evaluation
- Gemini image model (`gemini-3.1-flash-image-preview`) for reference frames
- Veo (`veo-3.1-fast-generate-001`) for video + audio generation
- Google ADK (`google.adk`) for the agent runtime
- `ffmpeg` to concatenate scenes into the final video

## Pipeline

1. `plan_scenes` — split a brief into scene plans (visual, narration, camera motion).
2. `generate_scene_image` — produce a reference frame per scene.
3. `generate_scene_video` — animate the frame into an 8s clip with narration.
4. `evaluate_scene` — score the clip; retry image or video on failure.
5. Concatenate all scenes with `ffmpeg` into `rag_explainer.mp4`.

## Files

- `Video_generation_agent.ipynb` — the full notebook.

## Resources

- [Agent Development Kit](https://google.github.io/adk-docs/)
- [Veo documentation](https://cloud.google.com/vertex-ai/generative-ai/docs/video/overview)
