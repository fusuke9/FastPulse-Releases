# FastPulse Releases

Official Android APK releases and automatic in-app updates for **FastPulse** (intermittent fasting, metabolic zones timeline, fasting-state aware food & drink journal, consolidated hydration, shareable fasting recap cards, weight tracker & check-in).

## Latest Release: **v2.3.0** (build 21)

- **Direct APK Download**: [FastPulse-latest.apk](https://raw.githubusercontent.com/fusuke9/FastPulse-Releases/main/FastPulse-latest.apk)
- **Update Manifest**: [version.json](https://raw.githubusercontent.com/fusuke9/FastPulse-Releases/main/version.json)
- **SHA-256**: `8d28ce84f6b74b48c25fe75f9f84fca9cc8ecb73221c9a48251f1cc83b608c91`

### What's New in v2.3.0
- **Medical & Wellness Disclaimer, Terms of Use & Limitation of Liability (Malaysia), and PDPA Privacy Notice**: Full in-app documents with operator contact (`skfong@qstarlabs.my`)
- **Timestamped Active Consent Gate**: Required unchecked acknowledgment during onboarding and via a one-time modal for existing users, persisted as `legalConsentVersion` (`1.0`) + `legalConsentAcceptedAt` in Firestore
- **`Legal, Safety & Privacy` Card in Profile**: Shows your accepted version & date, tappable document sheets, and direct email contact
- **Contextual Estimate Notices & >24h Safety Warning**: Subtle disclaimers next to Metabolic Zones, AI Meal Coach cards, BMI / goal ETA projections, Fast Summary sheets, and shared recap cards, plus an amber warning banner for extended custom fasts over 24 hours
