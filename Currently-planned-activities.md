# Fix media playback issues
 - [x] Dispose MediaPlayers when finished or failed
 - [x] Fix hanging when playing invalid files
 - [x] Fix images remaining locked when playing invalid files
 - [x] Fix crash when playing unrecognised video formats
 - [x] Fix crash calling stopVideo()
 - [x] Fix images being unlocked when audio has finished playing
 - [x] Fix stopAllAudio() only stopping the last playing occurrence of a file
 - [x] Clean up list of playing audio
 - [x] Stop previously playing video before starting a new one
 - [x] Close MIDI Sequencers when finished or failed
 - [ ] Fix null pointer reference in MIDI sequencer
 - [ ] Honour delay parameters when unable to show media

# API calls
- [ ] Rework to use reflection
  - [ ] AddCheckBox
  - [ ] AddEdgeStatistic
  - [ ] AddFetishActivityStatistic
  - [ ] AddModuleStatistic
  - [ ] AddOptionsList
  - [ ] AddResponseIndicator
  - [ ] AddResponseRegex
  - [ ] AddSettingsPanel
  - [ ] AddSpinner
  - [ ] AddStrokeStatistic
  - [ ] AddStrokingBPM
  - [ ] AddTextBox
  - [ ] CreateInput
  - [ ] CreateMediaURLFromFile
  - [ ] Custom
  - [ ] DebugMessage
  - [ ] DeleteVar
  - [ ] EndEdge
  - [ ] EndSession
  - [ ] ErrorMessage
  - [ ] EstimAPI
  - [ ] GetCurrentImageURL
  - [ ] GetStrokingBPM
  - [ ] GetThisSessionStatistics
  - [ ] GetTypeSpeed
  - [x] GetVar
  - [ ] IgnoreCurrentModule
  - [ ] IsEdging
  - [ ] IsImagesLocked
  - [ ] IsOnEdge
  - [ ] IsPlayingVideo
  - [ ] IsStroking
  - [ ] IsVariable
  - [ ] LoadCSS
  - [ ] LockImages
  - [ ] OpenLinkInBrowser
  - [ ] :face_with_head_bandage: PlayAudio
  - [ ] PlayCategoryVideo
  - [ ] :face_with_head_bandage: PlayVideo
  - [ ] RandomDouble
  - [ ] RandomInteger
  - [ ] RegisterResponse
  - [ ] RegisterSupportedVariable
  - [ ] RegisterVocab
  - [ ] ReplaceVocabularies
  - [ ] Run
  - [ ] RunOnGuiThread
  - [ ] SelectRandom
  - [ ] SendCustomMessage
  - [ ] SendInput
  - [x] SendMessage
  - [ ] SetActiveSender
  - [ ] SetDate
  - [ ] SetEdgeHold
  - [ ] SetResponseIgnoreDisabled
  - [ ] SetTempDate
  - [ ] SetTempVar
  - [ ] SetTextToSpeech
  - [ ] SetTypeSpeed
  - [x] SetVar
  - [ ] ShowCategoryImage
  - [x] ShowImage
  - [ ] ShowTeaseImage
  - [ ] Sleep
  - [ ] StartEdge
  - [ ] StartStroking
  - [ ] StopAudio
  - [ ] StopStroking
  - [ ] StopVideo
  - [ ] SystemMessage
  - [ ] ToggleEdgeDetection
  - [ ] ToggleEdgeHoldDetection
  - [ ] ToggleModuleDetection
  - [ ] ToggleStrokeDetection
  - [ ] UnlockImages
  - [ ] Wait
  - [ ] WakeScriptThread
  - [ ] WarningMessage
- [x] Ensure support for fractional values as well as integers
- [x] Ensure support for null parameters with explicit signature handlers

# Error feedback
- [ ] Show error message in place of blank image when an image couldn't be displayed
- [ ] Show error message in place of blank image when a video couldn't be displayed

# Internals
- [ ] Resolve cause of log message "SEVERE: Tried to add same text instance multiple times."
- [ ] Avoid use of script thread as synchronisation monitor

# Personality settings
- [ ] Review and refactor if required
- [ ] Fix panels becoming duplicated and empty after a second run of TAJ (as seen with Mischevious)
- [ ] Add support for colour settings

# Lazy Sub Interface
- [ ] Could be prettier
- [ ] Allow for more and custom options possibly

# Image ripping from reddit
- [ ] Determine current capability
- [ ] Improve if needed

# Themes
- [ ] Support more configurations of a theme
- [ ] Allow components to register options at load time
- [ ] Use binding for dynamic theme updates

# Statistic system
- [ ] Review and refactor if required

# Estim
- [ ] Review and test