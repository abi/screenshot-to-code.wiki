
Capture a screen recording of a website or app in action and have the AI build a functional prototype for you.

![google in app quick 3](https://github.com/abi/screenshot-to-code/assets/23818/8758ffa4-9483-4b9b-bb66-abd6d1594c33)


> IMPORTANT: Since this is an experimental feature and each LLM call is expensive (a few dollars), I would highly recommend setting up usage limits on your Anthropic account to avoid excess charges.

## Examples

**Google**

https://github.com/abi/screenshot-to-code/assets/23818/e4ca1c91-e9bc-4571-9a90-239aa0683039

[**Multi-step form**
](https://tally.so/templates/online-quiz/V3qOnk)

https://github.com/abi/screenshot-to-code/assets/23818/565edc82-e695-4359-a85e-a16ca5b41cd1

**ChatGPT**

https://github.com/abi/screenshot-to-code/assets/23818/1d206065-6be5-4eef-bd87-0a3793510ddc

## Setup

- Follow the [Getting Started instructions on the README](https://github.com/abi/screenshot-to-code?tab=readme-ov-file#-getting-started)
- Add the env var ANTHROPIC_API_KEY to backend/.env with your API key from Anthropic (screen recording to code uses the Claude 3 Opus model)
- You can record a video with the browser-based screen recorder or drag/drop a recorded video

## Tips for taking videos

* We extract 20 frames from your video so linger over each feature for a second or two.
* Doesn't work for long videos (recommend keeping videos to 30s or under)