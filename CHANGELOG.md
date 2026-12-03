# Changelog

## [Unreleased]
### Fixed:
- WalletConnect proof requests now prove for the connected account instead of a fixed account (usually the first).
- Fixed a possible crash when approving a WalletConnect connection with no account selected.
- Changing the passcode no longer leaves account proof data locked with the old passcode, which made later proof requests fail.

## [Released 3.5.3]
### Fixed:
- Rectify issue where accepting T&Cs was not persisted, continuing to block wallet import.

### Removed:
- Removed the Discover news feed tab.

## [Released 3.5.2]
### Fixed:
- Change contract update cost calculation to local computation instead of relying on the wallet proxy.
- Fixed wallet import being blocked by an incorrect Terms & Conditions acceptance prompt after the user had already accepted it

## [Released 3.5.1]
### Updates:
- Added suppport for configure delegation and smart contract sponsored transactions
- Refactored WalletConnect & QR Code Scanner Flow

## [Released 3.5.0]
### Updates:
- Added new onramp provider
- Added support for sponsored transactions
- Updated Swift SDK
- Added support of auditable ID credential-based ZK proofs

## [Released 3.4.4]
### Updates:
- Added ccd namespaces with genesis hash for WalletConnect.
- UI update WC flow

## [Released 3.4.2]
### Updates:
- Bump Reown to 2.0.0

## [Released 3.4.2]
### Updates:
- WalletConnect session proposal now correctly validates and filters namespaces by current chain
- Transaction details in WalletConnect sign screen now display formatted, user-friendly information instead of raw JSON
### Fixed:
- Fixed WalletConnect session proposal validation incorrectly rejecting proposals with mixed allowed/disallowed methods
- Fixed transaction details UI showing raw JSON instead of readable formatted data

## [Released 3.4.1]
### Updates:
- Updated Onboarding UI and UX
- Seed phrase is now saved automatically in the new Onboarding flow, with backup remaining optional
- WalletConnect now validates optional namespaces
- FCA compliance text updated across the app
### Fixed:
- Fixed missing error message for insufficient funds during staking cooldown
- Fixed users getting stuck on the Confirmation Screen when lacking CCD for fees

## [Released 3.3.11]
- fix PLT value formatter
- fix CCD Transfer with memo: add SwiftSDK v1.1.1.
- used same CBOR lib as SDK
- changed app name for production build -> Concordium Wallet

## [Released 3.3.10]
- Update QR scanner logic
- Fix decimals for the PLTs
- Fix token balance issue for PLTs
- iOS 26 UI fixes
- Updated app icon and splash screen

## [Released 3.3.9]
- Add tag for CIS-2 tokens on token details screen
- Remove duplication of the 'Description' text on token details screen
- Fix displaying of the 1 cooldown day
- Show token ID on the token list screen of the send token flow instead of name
- Handle metadata checksum mismatch

## [Released 3.3.8 Sep 23, 2025]
- Update Send Assets Flow with new SDK
- Ability to Send/Receive PLTs in CryptoX
- Update Swift SDK for PLTs in CryptoX
- Ability to receive notifications for PLT transfers

## [Released 3.3.7 Aug 28, 2025]
- Fix logic opening app by url schema; add additional check before opening app via file export flow.
- Fix Wert issue
- Bring back NFT setting
- Rollback Google analytics

## [Released 3.3.6]
- ID2.5 functionality (Reown)

## [Released 3.3.5]
- Add Banxa provider

## [Released 3.3.4]
- Remove EUROe from default token list for newly created accounts.
- Fixes an issue with social links
- Removed NFT section from settings screen

## [Released 3.3.3]
- Fixed an issue with the keyboard on the Earn screen
- Fixed an issue with the amount input field on the Earn screen
- Added SwiftSDK and replaced concordium-wallet-crypto-swift with a local package
- On the Buy screen, exchange sections are replaced with an external link

## [Released 3.3.2] Max 13, 2025

### Fixed
- Fix WertIO flow.

## [Released 3.3.1] May 5, 2025

### Fixed
- Fix an issue with password hashes.

## [Release 3.3.0] Apr 30, 2025

### Changed
- Analytics is now collected through Firebase (Google Analytics)
- Empy state Token logo
- Improved Wert onramp flow

### Removed
- USDT, USDC, ETH and WBTC tokens from the default token set

## [Release 3.2.2] Apr 3, 2025

### Changed
- Earn flow design
- Swipelux onramp flow

## [Release 3.2.1] Mar 14, 2025

### Fixed
- Crash while switching/removing/importing accounts
- Fetching of the account balances

## [Release 3.2.0] Mar 11, 2025

### Fixed
- Fix Transfer screen amount validation
- Crash while switching/removing/importing accounts
- Overall app & UI stability and improvements

### Changed
- Support Protocol 8

## [Released 3.1.0] Feb 20, 2025

### Changed
- Home screen design
- Account Selector design
- Token detail screen design
- Token management flow design
- Account settings update design
- Send flow design
- Receive flow design
- Onramp flow design
- Transaction history and activity screen design
- Improved onboarding flow
- UI transitions and animations

## [Released 3.1.1] Feb 27, 2025

### Fixed
- Fix send token insufficient funds validation
- Add saving state of the last selected account
- Removed redundant Bitfinex onramp option
- Telegram link in the Social section
- Crash while switching/removing/importing accounts
- Overall app & UI stability and improvements

### Changed
- UI of the Social section on About screen

## [Released 3.1.0] Feb 20, 2025

### Changed
- Home screen design
- Account Selector design
- Token detail screen design
- Token management flow design
- Account settings update design
- Send flow design
- Receive flow design
- Onramp flow design
- Transaction history and activity screen design
- Improved onboarding flow
- UI transitions and animations

## [Released 3.0.0] 2024-19-12

### Added
- New onboarding flow

### Changed
- Minimum iOS version to 16.4


## [Released 2.0.1] 2024-26-11

### Fixed
- An issue with recovering from file when app is opened
- An issue with displaying old feed
- Fixed Concordex connectivity issue.
- Improved recover from file journey.

## [Released 2.0.0]

### Removed
- Removed Shielding functionalty
- Removed old-legacy `Send Assets` flow

### Added
- Add Mainnet, Stagenet and Testnet schemas
- Setting up and updating validator pool commission rates
- Support for WalletConnect CCD transfer requests
- Ability to see full details of a WalletConnect transaction to sign
- Validation of metadata checksum when adding CIS-2 tokens
- Display of balance/ownership when adding CIS-2 tokens
- Wallet Connect, add `sign message` functionality
- Add new Unshield Assets flow
- Add CCD onramp flow
- Add News Tab
- Add Expport/Import Wallet Private key
- Add Push Notifications for incoming transactions both ccd and CIS2Token
- Support for Protocol 7 – reducing validation/delegation stake no longer locks the whole amount

### Fixed
- An issue where signing a text message through WalletConnect did not work
- An issue where a dApp could request to get a transaction signed by a different account than the one chosen for the WalletConnect session
- An issue where the identity name was off-center when the edit name icon was visible
- "Invalid WalletConnect request" message repeatedly shown if received a request with unsupported transaction type
- Exported private key for file-based initial account being incompatible with concordium-client
- Possibility of spamming the app with WalletConnect requests from a malfunctioning dApp
- Fix changing restaking options
- Fix app crash during identities recover process
- Fixed Send Assets Flow
- Fixed Wallet Connect connection issue

### Changed
- Baker/baking renamed to Validator/validating
- Removed all `anon*` references
- WalletConnect session proposals are now rejected if the namespace or methods are not supported, or if the wallet contains no accounts.
- WalletConnect transaction signing request now shows the receiver
(either smart contract or an account) and amount of CCD to send (not including CIS-2 tokens)
