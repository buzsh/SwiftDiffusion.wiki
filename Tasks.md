List of TODOs currently being worked on and prioritized.

## Core
- [ ] Transition to [Observation framework](https://developer.apple.com/documentation/Observation)
- [ ] Merge `PromptModel`, `StoredPromptModel` into singular model entity
  - [ ] Repeat for child models where ideal
  - [ ] Remove all unnecessary mapping functionality
  - [ ] Research how to best incorporate DirectoryObserver classes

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
  - [x] Isolate, modulate the prompt items for queuing
  - [x] Queue tracker for individual items
  - [ ] Add/remove items from queue
  - [ ] Async queue generation with completion handling

## Improvements

- [x] Rework PromptModel save states
  - [x] Save state triggers on sidebar item change
  - [x] Save state triggers on window/app close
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
- [ ] Setup proper SwiftData model migration plans, schemas

## Future

- [ ] Dynamically create views, functionality based on user config via API
- [ ] SwiftUI view builder for customizing dynamic views