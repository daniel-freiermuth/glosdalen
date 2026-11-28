# AnkiDroid Integration Architecture

This document describes the AnkiDroid integration: API-based card creation via AnkiDroid's
AddContentApi, with an intent-based backend used only when the API itself is unavailable or when the
user picks it explicitly.

All code lives in `app/src/main/java/com/glosdalen/app/backend/anki/`.

## Overview

1. **AnkiRepository** - Concrete `@Singleton` that ViewModels inject; picks a backend per call
2. **AnkiBackend** - Interface implemented by both backends (`isAnkiDroidAvailable`, `createCard`, `createCards`)
3. **AnkiApiRepository** - Preferred backend using AnkiDroid AddContentApi (through the `AnkiContentApi` seam)
4. **AnkiIntentRepository** - Backend using `ACTION_SEND` intents
5. **chooseAnkiImplementation** - Pure selection rule used by `AnkiRepository`

## Architecture Diagram

```
┌──────────────────────────────────────────────┐
│ DeepLSearchViewModel, CopilotChatViewModel,  │
│ CopilotKnowledgeViewModel, Anki*ViewModel    │
└─────┬────────────────────────────────────────┘
      │ injects
      ▼
┌──────────────────────────────┐
│ AnkiRepository  (@Singleton) │
├──────────────────────────────┤
│ + isAnkiDroidAvailable()     │
│ + isApiPermissionGranted()   │
│ + isApiEndpointAvailable()   │
│ + createCard()               │
│ + createCards()              │
│ + createCardViaIntent()      │
└─────┬────────────────────────┘
      │ chooseAnkiImplementation(apiAvailable, apiPermitted, intentAvailable)
      ▼
┌──────────────────────┐
│ AnkiBackend          │ ◄─── Interface
└─────┬───────┬────────┘
      │       │ implements
      ▼       ▼
┌──────────────────────┐  ┌──────────────────────┐
│ AnkiApiRepository    │  │ AnkiIntentRepository │
├──────────────────────┤  ├──────────────────────┤
│ + AnkiContentApi     │  │ + ACTION_SEND intent │
│ + Permissions        │  │ + front/back only    │
│ + Deck/model setup   │  │                      │
│ + Batch addNotes     │  │                      │
│ + Audio              │  │                      │
└──────────────────────┘  └──────────────────────┘
```

## Implementation Selection Logic

`AnkiRepository.createCard` / `createCards` / `isAnkiDroidAvailable` resolve a backend on every call,
using `chooseAnkiImplementation` (`AnkiRepository.kt`):

1. **API First**: Uses AnkiDroid AddContentApi when available and permitted
   - Checks if the AnkiDroid package is available and the API is constructible
   - If the permission is missing, triggers the permission request once (`triggerPermissionRequest`)

2. **Intent only when the API is unavailable**
   - Only when the AnkiDroid API itself is unavailable
   - If the API is available but permission is denied, card creation fails with
     `AnkiError.PermissionDenied` instead (the intent drops deck, note type, tags and audio,
     so silently substituting it would misreport success)
   - Users can still pick the intent path explicitly ("Via Intent" → `createCardViaIntent`)

3. **Unavailable**: `AnkiError.AnkiDroidNotInstalled`
   - When neither backend detects AnkiDroid

There is no retry or fallback after a backend has been chosen: a failure from the chosen backend is
returned as `Result.failure`.

## Key Features

### API Backend
- **Batch Operations**: `createCards` groups cards by (`deckName`, `noteType`) and makes one `addNotes`
  call per group; `createCard` delegates to it. Not atomic: it stops at the first failing group and returns
  `Result.failure`, but groups processed before it are already in AnkiDroid
- **Direct Database**: No user intervention required
- **Deck/Note Type Setup**: Creates missing decks; resolves `AnkiNoteType` models (including localized
  "Basic (and reversed card)" names via `findReversedModel`)
- **Audio**: Attaches `frontAudio` / `backAudio` as `[sound:...]` tags
- **Better UX**: Silent operation, stays in app

### Intent Backend
- **No Permissions**: Uses standard Android sharing
- **User Control**: User sees and can modify the card in AnkiDroid
- **Limits**: Sends only `front` (subject) and `back` (text); deck, note type, tags and audio are dropped.
  `createCards` sends one intent per card.

### Behaviour
- **Automatic Selection**: `chooseAnkiImplementation` picks the backend; rules above
- **Permission Handling**: Requests API permission when needed; denial is reported as `AnkiError.PermissionDenied`
- **Fail Loudly**: Errors surface as `Result.failure(AnkiError)`; map to UI text with
  `AnkiError.toUserMessage()` / `Throwable.toCardCreationErrorMessage()`
- **Logging**: Per-class log tags (see Troubleshooting)

## Usage Examples

### Basic Card Creation
```kotlin
val card = AnkiCard(
    noteType = AnkiNoteType.BASIC,
    front = "German Word",
    back = "Swedish Translation",
    deckName = "German::Swedish",
    tags = listOf("vocab", "de", "sv"),
    frontAudio = null, // optional File
    backAudio = null   // optional File
)

val result: Result<Unit> = ankiRepository.createCard(card)
result.onFailure { error -> showError(error.toCardCreationErrorMessage()) }
```

### Batch Card Creation
```kotlin
val cards = listOf(
    AnkiCard(noteType = AnkiNoteType.BASIC, front = "Hund", back = "hund", deckName = deck),
    AnkiCard(noteType = AnkiNoteType.BASIC_AND_REVERSED, front = "Katze", back = "katt", deckName = deck)
)

val result = ankiRepository.createCards(cards)
```

### Explicit Intent Path
```kotlin
// "Via Intent" button: bypasses selection; only front/back reach AnkiDroid
val result = ankiRepository.createCardViaIntent(card)
```

### Check Availability
```kotlin
if (ankiRepository.isAnkiDroidAvailable()) {
    // AnkiDroid installed; true even when the API permission is missing,
    // so card actions stay visible and the user gets the permission error.
    val permitted = ankiRepository.isApiPermissionGranted()
    val apiEndpoint = ankiRepository.isApiEndpointAvailable()
}
```

## Configuration

### Dependencies (app/build.gradle.kts)
```kotlin
dependencies {
    // AnkiDroid API
    implementation("com.github.ankidroid:Anki-Android:2.23.3")
    // ... other dependencies
}
```

### Repository Setup (settings.gradle.kts)
```kotlin
repositories {
    google()
    mavenCentral()
    maven { url = uri("https://jitpack.io") }
}
```

### Manifest Permissions (AndroidManifest.xml)
```xml
<!-- Package visibility for AnkiDroid detection on Android 11+ -->
<queries>
    <package android:name="com.ichi2.anki" />
    <intent>
        <action android:name="com.ichi2.anki.api.ADD_NOTE" />
    </intent>
</queries>
```

## Error Handling

Errors are `AnkiError` subtypes (`AnkiCard.kt`); `toUserMessage()` is exhaustive over them:

```kotlin
sealed class AnkiError(message: String? = null) : Exception(message) {
    object AnkiDroidNotInstalled : AnkiError("AnkiDroid is not installed")
    data class IntentFailed(val reason: String?) : AnkiError(reason)
    data class ApiNotAvailable(val reason: String) : AnkiError(reason)
    data class PermissionDenied(val reason: String) : AnkiError(reason)
    data class ApiError(val reason: String) : AnkiError(reason)
    data class DeckCreationFailed(val reason: String) : AnkiError(reason)
    data class ModelCreationFailed(val reason: String) : AnkiError(reason)
    data class CardCreationFailed(val reason: String) : AnkiError(reason)
}
```

## Testing

### Unit Tests (`app/src/test/java/com/glosdalen/app/backend/anki/`)
- `AnkiBackendSelectionTest` - `chooseAnkiImplementation` rules
- `AnkiApiRepositoryTest` - API backend against a fake `AnkiContentApi`
- `AnkiErrorMessageTest` - user-facing error messages
- `AddNotesCheckedTest` - `addNotes` result checking

### Manual / Device Testing
- AnkiDroid availability detection
- Card creation with real AnkiDroid app
- Permission request flows

## Maintenance Guidelines

### Adding New Features
1. Add the operation to `AnkiBackend` if both backends must support it
2. Implement it in `AnkiApiRepository` and `AnkiIntentRepository`
3. Expose it from `AnkiRepository`; change `chooseAnkiImplementation` only if selection rules change
4. Add a new `AnkiError` subtype if needed (the compiler then forces a `toUserMessage()` branch)
5. Add tests

### Handling AnkiDroid Updates
- API changes: Update `AnkiContentApi` / `AnkiDroidContentApi` and `AnkiApiRepository`
- Intent changes: Update `AnkiIntentRepository`

### Performance Considerations
- API backend is preferred for performance
- Intent backend adds user interaction overhead
- Batch operations only available via API

## Future Enhancements

1. **Caching**: Cache deck/model IDs for better performance
2. **Retry Logic**: Automatic retry with exponential backoff
3. **Analytics**: Track usage patterns and success rates
4. **Custom Models**: App-specific note types with custom fields
5. **Sync Integration**: Coordinate with AnkiDroid sync operations

## Troubleshooting

### Common Issues
1. **Permission Denied**: Ensure user grants API permission (`AnkiError.PermissionDenied`)
2. **API Unavailable**: Check AnkiDroid version compatibility
3. **Intent Failures**: Verify AnkiDroid can handle ACTION_SEND (`AnkiError.IntentFailed`)

### Debug Information
- Check logs with tags "AnkiRepository" (selection), "AnkiApiRepository" and "AnkiIntentRepository"
- "API available" / "API permitted" log lines show the inputs to `chooseAnkiImplementation`
- Monitor permission grant/deny flows
- Test with AnkiDroid API disabled in settings
