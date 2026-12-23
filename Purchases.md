Plus and Pro are sold in the App Store and on Google Play directly, through StoreKit 2 and Play
Billing (`in_app_purchase`). There is no RevenueCat, no account and no server of ours in between.

## Rules

- **A purchase counts only on the platform it was made on.** The store of that platform is the
  proof. Apple shares it across iPhone, iPad and Mac with the same Apple ID (Universal Purchase);
  Google Play across Android devices with the same Google account. No transfer between them.
- **Remembered on the device.** What the store last confirmed is kept under `plan_store_owned`
  (never in backups, see `FullBackup.keepsOut`), so the first screen is right without a network.
- **Play is asked once at every start.** `Plan.load` calls `StorePlanSource.current()`, which on
  Android lists the running purchases and acknowledges open ones; Google refunds unacknowledged
  purchases after three days. Apple delivers open transactions by itself at launch; the gateway
  finishes them.
- **Expiry from the store.** On Apple devices `Transaction.currentEntitlements` (StoreKit 2, channel
  `knx/native` → `storeEntitlements`) lists only paid, unrefunded, unexpired purchases, with the end
  of each subscription period. Play lists only running subscriptions. Without an answer the stored
  list counts: one-time purchases always, subscriptions until their known end; beyond that
  `Plan.paidGrace` (30 days from the last confirmation) bridges. A refund Apple reports
  (`revocationDate`) is definite: then `Plan.refundGrace` (3 days) applies.
- **Changing subscriptions.** Apple: one subscription group, Pro ranked above Plus; Apple prorates.
  Google: the new purchase replaces the running subscription (`ReplacementMode.withTimeProration`),
  otherwise both would run.

## Products

Same IDs in both stores; the app reads tier and period from the ID. Prices live only in the stores.

| ID | Kind | Price (DE) | Store details |
| --- | --- | --- | --- |
| `plus_yearly` | subscription, 7 days free | 24,99 € / year | Play base plan `yearly`, offer `trial-7d` |
| `plus_lifetime` | one-time (non-consumable) | 39,00 € | Play one-time product |
| `pro_yearly` | subscription, 14 days free | 149,00 € / year | Play base plan `yearly`, offer `trial-14d` |
| `pro_monthly` | subscription | 14,99 € / month | Play base plan `monthly` |

App Store: subscription group „Busclear“, levels Pro (`pro_yearly`, `pro_monthly`) above Plus
(`plus_yearly`).

Free trials are introductory offers in App Store Connect (`plus_yearly` 7 days, `pro_yearly`
14 days) and offers with a free phase for new customers on Google Play. The app shows a trial only
when the store reports it for this account: StoreKit 2 `isEligibleForIntroOffer` (channel
`knx/native` → `storeTrials`), and on Play the offer Google lists only to eligible accounts.

### Play Console settings

Set by hand for both subscriptions (`plus_yearly`, `pro_*`), in Monetize → Subscriptions →
settings of each base plan:

- **Grace period** on (7 days for yearly, 3 days for monthly): a failed renewal keeps the tier while
  Google retries the payment. Failed payments are a large share of Play cancellations.
- **Account hold** on (the rest of the 60 days): afterwards the subscription pauses instead of
  ending, and recovers when the payment method is fixed. The app needs nothing for either: Play
  lists the subscription while it is in grace, and `Plan.paidGrace` bridges a missing answer.

## Paywall

One tier at a time, chosen by audience (`lib/model/plan_offers.dart`): private users see Plus with
the yearly subscription as the primary button (with its trial) and the one-time purchase as a
quieter second choice; businesses see Pro yearly (14 days free) with Pro monthly as the second
choice. A switch changes the audience; a locked Pro tool shows only Pro. The paywall opens on Plus
for Free users and on Pro for Plus owners.

Two one-time nudges (`lib/model/plan_hints.dart`, flags under `plan_`, so backups leave them out):

- **Plus hint:** at the first incoming telegram from a real bus (not the demo house), Free users
  get a closable notice offering Plus, once ever. Not where nothing can be bought
  (`PURCHASES=false`, add-on, Linux, beta).
- **Pro guide:** for 30 days after the store first confirmed Pro on the device (`plan_pro_since`,
  set when Pro follows a lower tier, so earlier subscribers do not get it), the start page names
  the main Pro tools until it is closed.

## Builds

The switch is `PURCHASES`, the same in every Kalkar IT app (`tool/werkbank/STANDARD.md`,
"In-app purchases"). `tool/release.sh ios|android|macos` sells by default
(`--dart-define=PURCHASES=true`); TestFlight testers and Play licence testers buy in the sandbox,
free of charge, so a test build is the build that ships. `PURCHASES=false tool/release.sh …` builds
without purchases and everything unlocked. Without the define (`flutter run`, forks) a release
build stays Free; debug builds stay free, and `--dart-define=PLAN=free|plus|pro` forces a tier
outside release builds.

Until 1.15 beta builds (`BETA=1`) unlocked everything for testers, switched remotely by
`site/static/app/beta.json`. That switch is gone; the file stays online until the last such
TestFlight build has expired, because those builds end their beta (and start the testers'
thank-you) when it disappears. The thank-you itself (`Plan.rewardUntil`) still runs.

## Not covered

Windows (Paddle licence, `LicensePlanSource`) and Pro Team (account, `supabase/functions`) have
their own paths. Account purchases go through the web shop at Paddle with the account ID in
`custom_data`; `paddle-webhook` links them in `account_purchases`, and `entitlements` reads tier and
team seats (quantity of a `pro_team_*` price) from Paddle. Store purchases never reach the account.
