List of TODOs currently being worked on and prioritized.

## Features

- [ ] CoreML
  - [ ] Simple prompts foundation
  - [ ] Additional configuration
- [ ] Python
  - [x] Simple prompts foundation
  - [x] VAEs
  - [x] LoRAs
  - [ ] ControlNet (IPAdaptor, ...)
  - [ ] Img2Img
  - [ ] Plugins (AnimateDiff, ...)

## Improvements

- [ ] Rework PromptModel save states
  - [ ] Save state triggers
- [ ] Rework PromptModel onChange modifiers
- [ ] Rework model checkpoint pre-loading to work with existing UI
  - [x] TypeError handlers (present user with issue status)
  - [ ] Failed model load state handlers (present user with issue status)
- [ ] Restart script environment
  - [ ] Reset app variables on new script load