Maclean Phone

Maclean Phone is an Android cellular dialer, contacts/CRM and SIP/VoIP application developed for home and business use by Maclean Of Duart Enterprises.

Maclean Phone 1.5.4

Private communications. Personal control. Professional functionality.

Maclean Phone is an open-source, privacy-focused Android telephone, contact management, CRM and SIP/VoIP application developed by Maclean Of Duart Enterprises Corp. for personal, professional and business communications.

It combines conventional cellular calling with advanced contact management, local caller intelligence, call recording, visual voicemail, customizable accessibility controls and a bilingual automated business telephone directory without requiring a proprietary cloud account.

Application information| Details
Application| Maclean Phone
Version| 1.5.4
Version code| 25
Developer| Maclean Of Duart Enterprises Corp.
License| GNU AGPL v3.0
Minimum Android| Android 8.0 (API 26)
Target Android| Android 16 (API 36)
Package| com.macleanofduartenterprises.phone
Distribution| Universal APK
Website| https://macleanofduartenterprises.com

1. Principal features

- Native Android cellular telephone and dialer.
- SIP/VoIP communications.
- English and Russian automated business directory (IVR).
- Integrated contact management and CRM.
- Local caller identification and spam detection.
- Manual call recording.
- Carrier visual voicemail and local voicemail management.
- Multiple calling accounts and SIM selection.
- Conference calling and call forwarding.
- Extensive appearance and accessibility customization.
- Local-first architecture without advertising or analytics SDKs.

2. Telephone and dialer

Maclean Phone can replace the standard Android telephone application while retaining native Android Telecom integration. It supports incoming and outgoing calls, dialing from contacts, recent calls, favorites and international telephone numbers.

3. Active call controls

The in-call interface provides controls for managing telephone conversations, including mute, hold, speaker, recording, dial pad, additional calls and ending calls. Essential call controls remain accessible while navigating supported in-call pages.

4. Multiple SIM and calling accounts

Configure the preferred outgoing calling account using:

- System-default calling account.
- Ask before every call.
- Specific physical SIM card.
- Supported SIP/VoIP account.

Available accounts depend on the device and installed telephone services.

5. Incoming call identification

Incoming calls can display both the remote caller's identity and the telephone number or account being called. This is particularly useful for users managing personal, business, Google Voice and SIP telephone numbers on one device.

Destination information is displayed when supplied by Android Telecom.

6. Conference and group calling

Add additional participants, merge calls, switch between active and held calls, and manage conference participants where supported by the selected carrier or calling service.

7. Call history

The recent calls interface provides access to incoming, outgoing and missed calls, with filtering for contacts, spam and non-spam calls. Unknown numbers can be added directly to the integrated contact editor.

8. Local caller intelligence

Maclean Phone includes Llama Local Caller Intelligence, which evaluates caller information using locally available contacts, blocked numbers, caller annotations and call history.

Caller information does not need to be uploaded to a remote identification service. This is a local caller-risk system rather than a bundled generative AI model.

9. Caller annotations

Unknown callers can be assigned locally stored identifying information, including names, relationships and businesses, without creating a permanent Android system contact.

These annotations assist with identification during subsequent calls.

10. Spam protection and call blocking

Maclean Phone supports Android's Caller ID & spam role, local blocked-number management and caller-risk evaluation. It does not require a subscription to a commercial caller-identification database.

11. Speed dialing

Assign frequently called telephone numbers to digits 1–9. Enter the configured digit and press Call to dial the associated telephone number.

12. Integrated contact management

The Contacts section provides a comprehensive contact editor supporting:

- First, middle and last names.
- Nicknames, households and companies.
- Contact photographs and birthdays.
- Multiple telephone numbers and email addresses.
- Mailing addresses, fax numbers and websites.
- Custom fields, labels and notes.
- Favorites and custom contact groups.

13. Integrated CRM

The local customer relationship management system extends ordinary contacts with business-specific information, including customer stages, services, representatives, referral sources, notes and next actions.

It is designed for independent contractors, entrepreneurs, small businesses and personal relationship management.

14. Contact storage

Storage| Description
Maclean Phone| Private application contact database
Phone contacts| Android system contact provider
SIM card| Supported writable SIM contact storage

SIM storage capabilities depend on the device. Extended CRM information remains in the local application database.

15. Contact import and export

Maclean Phone supports vCard contact import and export, contact merging, and integration with supported Android contact viewing, editing, creation and selection requests.

Application-only CRM contacts remain separate from externally accessible Android contact-provider records.

16. Favorites and navigation

Frequently used contacts can be marked as favorites. The application supports configurable opening pages, contact searching, sorting and simplified navigation.

17. Manual call recording

Telephone conversations can be recorded manually through the in-call recording controls.

Recording features include:

- Manual start and stop.
- Microphone-first recording.
- Speaker-assisted recording of both voices.
- Recording consent reminder.
- AAC/M4A audio format.
- Automatic finalization when a call ends.
- Direct access to completed recordings.

Recording never starts automatically. Android and device manufacturers may restrict cellular call recording.

18. Recording storage

Select a writable Android storage folder for completed recordings. The selected folder remains configured across application and device restarts.

The default location on Android 10 and newer is:

"Music/Maclean Phone/Call Recordings"

Completed recordings are verified before successful saving is reported.

19. Audio routing

Hold the Speaker control for approximately three seconds to access available audio endpoints.

Supported endpoints may include the telephone earpiece, loudspeaker, Bluetooth devices, wired headphones, USB audio and compatible hearing devices.

20. Carrier visual voicemail

Maclean Phone includes an integrated visual voicemail inbox using Android's voicemail provider.

Where supported, users can view:

- Caller name and telephone number.
- Message date, time and duration.
- Read and unread status.
- Available voicemail audio.
- Carrier-provided transcription.

Messages can be played directly without dialing the voicemail service when Android exposes the corresponding audio.

21. Voicemail management

Supported voicemail operations include:

- Play and stop voicemail recordings.
- Return calls directly.
- Share voicemail recordings.
- Save audio files to the device.
- Mark messages as read.
- Delete voicemail messages.

Carrier synchronization depends on the carrier's visual voicemail implementation. Traditional voicemail dial-in remains available as a fallback.

22. Local voicemail library

The application provides a separate local voicemail library for managing audio recordings associated with caller names and telephone numbers.

Locally imported messages can be played, shared, saved and deleted independently of the carrier's voicemail system.

23. Custom voicemail greetings

Users can select, preview, replace and remove personal greeting audio files for use with the application's SIP/VoIP answering functionality.

Custom greetings are intended for communication transports controlled by Maclean Phone. Cellular carrier voicemail greetings remain subject to carrier capabilities.

24. SIP/VoIP communications

Maclean Phone integrates the open-source Linphone SDK to provide provider-neutral SIP/VoIP functionality.

Supported capabilities include SIP registration, incoming call handling, audio communication, configurable transport protocols, automatic answering and SIP transfers.

Protocol| Support
SIP over UDP| Yes
SIP over TCP| Yes
SIP over TLS| Yes
SIP REFER| Yes
DTMF telephone events| Yes
SIP INFO| Yes

An appropriate SIP service or server account is required. TLS signaling alone does not guarantee end-to-end encrypted voice communication.

25. Automated business telephone directory

The integrated Interactive Voice Response (IVR) system allows a smartphone to function as a configurable business telephone answering directory.

The system supports automatic answering, greeting playback, language selection, department selection and routing to configured destinations.

- Press 1 for English.
- Press 2 for Russian.
- Select the appropriate department or directory entry.
- Transfer to the configured SIP destination or execute the assigned menu action.

26. IVR customization

The business directory supports:

- Configurable answering delays.
- English and Russian prompts.
- Directory entries for digits 0–9 and #.
- Configurable SIP destinations.
- Repeat-menu actions.
- Timeouts and retries.
- Fallback actions.
- Integrated menu simulation.

27. Call forwarding

Configure supported carrier forwarding conditions, including all incoming calls, busy lines, unanswered calls and unavailable lines.

SIP forwarding can route calls to supported telephone numbers or SIP destinations. Carrier forwarding codes and provider transfer permissions determine availability.

28. Google Voice compatibility

Maclean Phone does not take ownership of Android's outgoing call-redirection role, allowing Google Voice to retain that role where supported.

Google Voice is optional and is not required for Maclean Phone's ordinary cellular or SIP functionality.

29. Appearance customization

Maclean Phone provides extensive visual customization, including:

- Light, dark and system themes.
- Custom accent, background and text colors.
- Personal background photographs.
- Adjustable application-panel transparency.
- Adjustable text-background transparency.
- Custom text-highlight corner shapes.
- Maclean Of Duart ancient dress tartan default background.

30. Accessibility

Accessibility features include TalkBack semantics, additional text scaling, larger controls, high-contrast options, visual incoming-call alerts, caller announcements, simplified mode and preferred hearing-device routing.

The application also provides access to Android's protected power-button-ends-call setting.

31. Ringtones and notifications

Configure incoming-call ringtones, vibration, missed-call sounds, missed-call vibration, caller announcements, flip-to-silence, swipe-to-answer and editable quick responses.

Android notification settings remain accessible from within the application.

32. Privacy and security

Maclean Phone follows a local-first architecture designed to minimize unnecessary external data collection.

Privacy feature| Implementation
Advertising SDKs| None declared
Analytics SDKs| None declared
Telemetry SDKs| None declared
Firebase| Not declared
Google Play Services| Not required by declared dependencies
Caller intelligence| Local processing
CRM database| Local storage
SIP password protection| Android Keystore AES/GCM
Proprietary cloud account| Not required
Internet access| Required for SIP/VoIP

Android backup is enabled subject to the application's backup exclusion rules. SIP secrets are specifically protected.

33. Installation and setup

1. Install the universal APK.
2. Open Maclean Phone.
3. Select the default-phone or SIP-only operating mode.
4. Grant the permissions required for the desired features.
5. Configure contacts, calling accounts and voicemail.
6. Optionally configure caller identification and spam protection.
7. Configure the SIP provider and business directory if required.
8. Customize appearance, accessibility and recording preferences.

For continuous SIP registration, Android battery restrictions may need to be adjusted.

34. Technical specifications

Component| Specification
Programming language| Kotlin 2.3.10
User interface| Jetpack Compose / Material 3
Java compatibility| Java 17
Compile SDK| 36
Android Gradle Plugin| 9.1.0
Gradle| 9.4.0
SIP engine| Linphone SDK 5.4.124
Dependency injection| Hilt
Contact database| SQLite

The universal APK supports the following architectures:

- arm64-v8a
- armeabi-v7a
- x86_64
- x86

35. Building from source

Build requirements:

- JDK 17.
- Android SDK Platform 36.
- Compatible Android Build Tools.
- Gradle 9.4.0 or the included Gradle wrapper.

Build with testing and lint verification:

"./gradlew testDebugUnitTest lintRelease assembleRelease"

Build the release APK:

"./gradlew assembleRelease"

The release APK is normally generated under:

"app/build/outputs/apk/release/"

36. Release signing

Private release-signing keys and credentials are excluded from the public source archive.

Release signing is configured using external environment variables:

- MACLEAN_RELEASE_STORE_FILE
- MACLEAN_RELEASE_STORE_PASSWORD
- MACLEAN_RELEASE_KEY_ALIAS
- MACLEAN_RELEASE_KEY_PASSWORD

Without these variables, Gradle produces an unsigned release APK.

To maintain update compatibility with an existing installation, use the original release-signing certificate.

37. Licensing and acknowledgments

Maclean Phone is distributed under the GNU Affero General Public License version 3.

Third-party components retain their respective licenses.

Component| License
Maclean Phone| AGPL v3
Original Amadz dialer| Apache 2.0
Linphone SDK| GPL v3

Relevant license documents are included in the source archive:

- LICENSE-AGPL-3.0.txt
- LICENSE.txt
- COPYING.GPL-3.0
- THIRD_PARTY_NOTICES.md

Original project: https://github.com/msusman1/Amadz

SIP engine: https://gitlab.linphone.org/BC/public/linphone-sdk

38. What's new in version 1.5.4

- Improved persistent call-management controls.
- Improved access to mute, hold, speaker and other in-call functions.
- Refined audio-output selection and routing.
- Improved carrier visual voicemail integration.
- Updated local voicemail management.
- Configurable SIP greeting audio.
- Continued support for integrated contacts and CRM.
- Universal architecture support.
- Continued privacy-focused development.

The release maintains the existing application package identifier and advances the version code to 25.

39. SHA-256 verification

Maclean-Phone-1.5.4-universal.apk

"93b7a9791a3282fd464b4333581af31ad520800d103d57919473008e01f0c043"

Maclean-Phone-1.5.4-Source.zip

"61590f8e58066c6dc0f2393cab11bf87377281c1365f3cf386f29bfffddb7cd0"

Verify the files on Ubuntu or Linux using:

"sha256sum Maclean-Phone-1.5.4-universal.apk"

"sha256sum Maclean-Phone-1.5.4-Source.zip"

40. Development philosophy

Maclean Phone is developed to provide greater personal control over telephone communications, reduce reliance on proprietary services, protect user privacy and provide practical communications tools for individuals, families and businesses.

Private communications. Personal control. Professional functionality.

Developed by Maclean Of Duart Enterprises Corp.

Copyright © 2026 Maclean Of Duart Enterprises Corp.

https://macleanofduartenterprises.com

Distributed under the GNU Affero General Public License v3.0.
- Multiple SIM / Android calling-account support, including system default, ask-each-time and a specific enabled account.
- Calling-account identity and available number/provider information where Android exposes it.
- Calling-from and called-line information kept distinct from the remote caller's number.
- Incoming call UI, call notifications, lock-screen handling and configurable answer gestures.
- Home opening-page selection (Contacts, Recents or last used).
- Assisted dialing and regional number formatting settings.
- Configurable quick responses for incoming calls.
- Flip-to-silence setting where supported.
- Call control button accessibility
- built in database you build with a record and no contacts saved. It simply provides you with a place to note the call and who it was from. in database you build with a record and no contacts saved. It simply provides you with a place to note the call and who it was from.

Google Voice and External-Origin Calls (1.4.9)

- External-origin call screen handling option in phone settings.
- When enabled, Maclean Phone suppresses its own automatic foreground call-screen launch for the applicable outgoing cellular-call path, while retaining Android Telecom call tracking and controls.
- Intended to reduce unwanted UI takeover when an external application, such as Google Voice, initiates a carrier call.
- Existing ordinary SIM calling functionality remains available.
- The option is disabled by default to preserve existing behavior.
- Google Voice retains control of its own account, caller-ID routing and carrier access-number arrangements.
- This feature does not modify Google Voice, change carrier caller ID, or guarantee that Google Voice will display its own in-call interface during a SIM-carried call.

Contacts and Favorites

- Contact browsing, searching, creating, editing and deleting.
- Contact photos and contact details.
- Multiple phone numbers and other contact information.
- Contact grouping and organization.
- Favorites for frequently called contacts.
- VCF/vCard contact import and export.
- Integration with Android contact information where permitted.
- Contact actions from call history.
- Contact-name display in place of raw phone numbers when a matching contact is available.

Integrated CRM

- Contact and customer relationship management.
- CRM-linked contact information.
- Contact notes and organizational details.
- Business-oriented contact records.
- Integration between phone contacts and CRM functions.
- Contact management designed for both personal and business use.

Recent Calls and Call History

- Incoming, outgoing and missed-call history.
- Contact names and telephone numbers.
- Call timestamps and available call details.
- Redial and callback functions.
- Contact creation from recent calls.
- Call-history management.
- Android call-log integration, subject to permissions and platform restrictions.

Calling Accounts and SIM Management

- Use the Android default calling account.
- Ask which SIM or calling account to use.
- Select a preferred physical SIM.
- Display available calling accounts.
- Display account identity information when available.
- Preserve the distinction between outgoing SIM identity and the remote party's number.
- Support Android-managed call routing.

SIP/VoIP Integration

- Integrated SIP/VoIP account configuration.
- Internet-based calling support.
- SIP account registration and status information.
- SIP account management.
- Configurable SIP service settings.
- SIP calling functionality where supported by the configured provider and application components.
- SIP/VoIP audio controls.
- Noise and echo reduction settings for supported VoIP audio paths.

SIP functionality depends on the configured provider, network connectivity, supported codecs and the application's SIP implementation.

Business IVR — Interactive Voice Response

- Automated business telephone directory.
- English and Russian language menu support.
- Configurable IVR directory entries.
- Custom call-routing options.
- Language-based menu selections.
- Business-oriented incoming SIP/VoIP call handling.

Example:

"Press 1 for English."

"Press 2 for Russian."

Callers can then be directed according to the configured IVR directory.

The IVR requires a compatible SIP/VoIP calling arrangement. It does not independently intercept ordinary carrier calls.

Call Forwarding

- Carrier call-forwarding configuration.
- Forward all calls.
- Forward when busy.
- Forward when unanswered.
- Forward when unavailable.
- SIP/VoIP call-forwarding settings where supported.
- Forwarding destination configuration.

Carrier forwarding requires support from the mobile network and may use carrier-specific activation codes.

Voicemail

- Voicemail access.
- Voicemail number configuration.
- Calling-account-related voicemail settings where available.
- Access to carrier-provided voicemail services.

Group Calling and Conferencing

- Android-supported conference calling.
- Group-call management where supported.
- Multiple-call state handling.
- Available call merging and management controls.

Conference availability depends on the carrier, Android telephony implementation and calling account.

Call Recording

- Manual call-recording controls.
- Start Recording and Stop Recording functions.
- Recording status indication.
- Recording storage and access functionality.
- Configurable recording destination where supported.
- Local management of recordings.

Recording is not intended to start automatically without user action.

Important: Android may restrict access to cellular-call audio. Some devices may capture microphone audio only, rather than both sides of a call. Recording availability and quality depend on the device, operating system, audio routing and permissions.

Caller ID and Caller Intelligence

- Incoming caller identification.
- Contact-based caller recognition.
- Local caller information where available.
- Caller announcements.
- Caller-related information displayed during incoming calls.
- Integration with contact records and call history.
- Caller screening and spam-related functionality where supported.

Caller information depends on available local data, Android permissions and supported screening interfaces.

Blocked Numbers and Call Screening

- Blocked-number management.
- Android-supported call-screening integration.
- Caller blocking controls.
- Management of unwanted calls.
- Built in database you build with a record and no contacts saved. It simply provides you with a place to note the call and who it was from. in database you build with a record and no contacts saved. It simply provides you with a place to note the call and who it was from.


Some call-screening functions require Android role assignment or system permissions.

Accessibility

Maclean Phone includes accessibility-oriented settings and controls:

- TalkBack compatibility.
- Text scaling from 100% to 200%.
- Large Controls.
- High Contrast.
- Visual incoming-call alerts.
- Caller announcements.
- Simplified Mode.
- SIP/VoIP noise and echo reduction.
- Hearing-device audio routing where supported.
- Configurable call-answer interaction.

Simplified Mode

Simplified Mode provides larger, easier-to-use controls for:

- Favorites.
- Keypad.
- Recent Calls.
- Voicemail.
- Settings.

Audio and Hearing Support

- Speakerphone controls.
- Microphone muting.
- Available Bluetooth and connected-device audio routes.
- Hearing-device routing where exposed by Android.
- SIP/VoIP noise reduction.
- SIP/VoIP echo reduction.
- Audio route selection during supported calls.

Cellular audio processing is primarily controlled by Android, the modem and the phone manufacturer.

Appearance and Interface Customization

- Light and dark appearance options where available.
- Custom background settings.
- Panel appearance controls.
- Panel opacity adjustment from 1% to 100%.
- Configurable opening page.
- Call-screen appearance and interaction settings.
- Interface adjustments for accessibility and readability.

Notifications

- Incoming-call notifications.
- Missed-call notifications.
- Call-status notifications.
- Notification-related settings.
- Android notification-channel integration where applicable.

Notification behavior depends on Android permissions and system settings.

Security and Privacy

- Android permission-based access to telephone and contact functions.
- Local contact and call-history integration.
- Android-managed cellular call handling.
- Application-specific settings storage.
- Call-screen behavior controls.
- No requirement to replace Android's cellular telephony infrastructure.
- AGPLv3 source licensing.

Important security distinction: Standard SIM-based cellular calls are not end-to-end encrypted by Maclean Phone. Cellular-network encryption, where present, is managed by the carrier and modem.

SIP/VoIP security depends on the configured transport, media-encryption capabilities and provider.

Application Settings

Settings include applicable controls for:

- Calling accounts.
- SIM selection.
- SIP/VoIP configuration.
- Business IVR.
- Call forwarding.
- Voicemail.
- Call recording.
- Contacts and call behavior.
- Caller identification.
- Blocked numbers.
- Accessibility.
- Audio.
- Appearance.
- Notifications.
- External-origin call-screen handling.
- Application information.

Installation

1. Download the latest Maclean Phone APK from GitHub Releases.
2. Allow Android to install applications from the selected source.
3. Open the APK.
4. Select Install.
5. Launch Maclean Phone.
6. Grant the necessary telephone, contacts, microphone, notification and call-related permissions.
7. Set Maclean Phone as the default phone application if you want its full cellular dialer functionality.
8. Configure your preferred SIM, calling account and other settings.

Some features require additional Android permissions or roles.

Updating

Install a newer APK directly over the existing application.

Do not uninstall the previous version first if you want to retain your application data and settings.

To install as an update, the new APK must use:

- The same application ID.
- A compatible signing certificate.
- An appropriate updated version code.

Existing data should be backed up before significant updates.

Technical Information

- Application: Maclean Phone
- Version: 1.4.9
- Version code: 20
- Package: "com.macleanofduartenterprises.phone"
- Platform: Android
- Minimum SDK: 26
- Target SDK: 36
- Compile SDK: 36
- Language: Kotlin/Android
- License: GNU AGPLv3, subject to bundled third-party notices

Important Limitations

Google Voice

Google Voice carrier calling can use a linked cellular SIM while maintaining Google Voice's number routing.

Maclean Phone's external-origin call-screen setting can suppress its own automatic foreground launch, but it cannot force Google Voice to display its proprietary calling interface.

Call Recording

Android and device manufacturers may restrict call-audio capture. Recording both sides of a cellular call is not guaranteed.

SIP/VoIP

SIP features require compatible account configuration, network connectivity and supported provider functionality.

Carrier Call Forwarding

Forwarding depends on the cellular carrier and supported service codes.

Audio Processing

Cellular noise cancellation and echo processing are primarily controlled by Android and device hardware. Application-level audio processing applies to supported VoIP paths.

Hearing Devices

Hearing-device compatibility depends on Android, the device hardware and available audio routes.

Encryption

Maclean Phone does not currently provide independent end-to-end encryption for ordinary SIM-based voice calls.

Version 1.4.9 Highlights

- Added External-origin call screen handling.
- Added configurable suppression of automatic outgoing call-screen foreground launches.
- Improved compatibility behavior for calls initiated by external applications such as Google Voice.
- Preserved Android Telecom call tracking and call management.
- Preserved existing cellular calling functionality.
- Maintained existing calling-account and SIM selection capabilities.
- Updated application version to 1.4.9.
- Updated version code to 20.

Earlier Features and Development

The application has evolved from a standard Android dialer into a combined cellular phone, SIP/VoIP and contact-management application.

Earlier functionality includes:

- Standard cellular calling.
- Multiple SIM selection.
- SIP/VoIP integration.
- Business IVR.
- English and Russian IVR menus.
- Call forwarding.
- Voicemail configuration.
- Manual recording.
- Contacts and Favorites.
- Call history.
- Caller identification.
- Blocked-number management.
- Integrated CRM functionality.
- Accessibility controls.
- Audio routing and processing settings.
- Appearance customization.
- Notification controls.
- Calling-account configuration.

Version 1.2.0 Highlights

- Added Accessibility & Audio settings.
- Added TalkBack support.
- Added text scaling.
- Added Large Controls.
- Added High Contrast.
- Added visual call alerts.
- Added caller announcements.
- Added Simplified Mode.
- Added SIP/VoIP noise and echo reduction.
- Added hearing-device support.
- Added Calling Accounts controls.
- Added SIM selection controls.
- Added SIP/VoIP registration status.
- Expanded panel opacity adjustment to 1%–100%.

Licensing

Maclean Phone is distributed under the GNU Affero General Public License version 3 (AGPLv3), subject to the licensing terms and notices of included third-party components.

See the included license and source files for additional information.

Developer

Maclean Of Duart Enterprises

Android phone application with cellular calling, contacts, CRM and SIP/VoIP integration for home and business use.

Website: https://macleanofduartenterprises.com

Maclean Phone — Version 1.5.3
