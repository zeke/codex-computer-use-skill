# iPhone Mirroring

- Use the Mac accessibility tree for connection status and screenshots for the phone. Resume can leave the phone connecting; wait for a live screen before sending a shortcut. The host tree can stay unchanged while the phone changes.
- Command-1 opens Home, Command-2 opens App Switcher, and Command-3 opens Spotlight. If Spotlight doesn't appear, use Search on Home. Confirm the app result before Return. Tap the center of the icon and use scroll for lists. Check a visible landmark after scrolling.
- Use coordinates from the current screenshot according to the tool's convention. On the tested Mac, halving the screenshot coordinates hit the wrong control. Refresh after resizing or navigating.
- Test a short sample in the actual field. In Settings search, bulk typing kept ASCII case and punctuation but dropped an accented character; direct paste inserted nothing. In Calculator, bulk typing did nothing but batched taps worked. In Simplenote, paced ASCII keypresses helped, but autocorrect changed case. Verify important text after saving and reopening.
- If recording is requested and the phone recorder is unavailable during mirroring, use an authorized Mac capture cropped to the mirror. Test playback and crop with a short sample; leave the microphone off unless needed.

For independent observations, see [iPhone Mirroring validation](https://github.com/YusukeIt0/codex-iphone-mirroring-skills/blob/main/docs/validation.md). For regression-test design, see [mac-agent-bench](https://github.com/PrithviSeran/mac-agent-bench).
