List of TODOs currently being worked on and prioritized.

## Features

- [ ] CoreML
  - [ ] Simple prompts foundation
  - [ ] Additional configuration
- [ ] Python
  - [x] Simple prompts foundation
  - [x] Txt2Img
  - [x] VAEs
  - [x] LoRAs
  - [ ] ControlNet (IPAdaptor, ...)
  - [ ] Img2Img
  - [ ] Plugins (AnimateDiff, ...)
- [ ] Prompt Generation Queue
  - [ ] QueueView
  - [ ] Add/remove PromptModel items from queue
  - [ ] Async queue generation with completion handling

## Improvements

- [ ] Rework PromptModel save states
  - [ ] Save state triggers on sidebar item change
  - [ ] Save state triggers on window/app close
- [x] Rework PromptModel onChange modifiers
- [x] Stored image previews
  - [x] Stored image compression
  - [x] Stored image cache
- [ ] Rework model checkpoint pre-loading to work with existing UI
  - [x] TypeError handlers (present user with issue status)
  - [ ] Failed model load state handlers (present user with issue status)
- [ ] Restart script environment
  - [ ] Reset app variables on new script load
  - [ ] Refactor 'Disable VRAM optimizations' setting to reload instead of restart app