
# AppStoreExtractor

Extract Apple's original AppStore.app from iOS firmware.

## Target firmware

- Device: iPhone 13
- Product: iPhone14,5
- iOS: 27.0
- Build: 24A437

## Usage

1. Open the Actions tab.
2. Select Extract AppStore.app.
3. Press Run workflow.
4. Wait for extraction to finish.
5. Open the successful workflow run.
6. Download AppStore-iOS27-24A437.

## Output

AppStore-iOS27.zip

Contains the original AppStore.app bundle,
including its Info.plist, executable, assets
and other extracted resources.

## Extraction

Uses blacktop/ipsw with remote APFS extraction
and firmware decryption-key lookup.

## Credits

- blacktop/ipsw
- Apple (original firmware)
