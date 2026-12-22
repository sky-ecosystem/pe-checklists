# Spell Crafter Mainnet Workflow

[General guidelines](./general-guideline.md)

## Mainnet

Repo: https://github.com/sky-ecosystem/spells-mainnet

### Spell coordination schedule

| Responsible | Stage                                              | Deadline                        |
|:------------|:---------------------------------------------------|:--------------------------------|
| Governance  | Exec Sheet is created                              | 15:00 UTC Week 1 Tuesday        |
| All         | Agreement is reached on the content and roles      | 15:00-15:30 UTC Week 1 Tuesday  |
| Crafter     | Spell is cleaned up (for external contributions)   | 16:00 UTC Week 1 Wednesday      |
| External    | External code is contributed via PR (if needed)    | 23:59 UTC Week 1 Friday         |
| Governance  | Exec Sheet is finalised and fully confirmed        | 23:59 UTC Week 1 Friday         |
| Crafter     | Spell is crafted (without the Exec Hash)           | 16:00 UTC Week 2 Monday         |
| BA Labs     | Announce final rate changes (if needed)            | 12:00 UTC Week 2 Tuesday        |
| Reviewers   | Spell code is reviewed (against the Exec Sheet)    | 16:00 UTC Week 2 Tuesday        |
| Governance  | Exec Doc is merged                                 | 16:00 UTC Week 2 Tuesday        |
| Crafter     | Spell code review is addressed, Exec Hash is added | 12:00 UTC Week 2 Wednesday      |
| Reviewers   | Spell code is reviewed (against the Exec Doc)      | 16:00 UTC Week 2 Wednesday      |
| Crafter     | Spell is deployed, Testnet is created              | 12:00 UTC Week 2 Thursday       |
| Spell team  | Spell development team having a sync call          | 14:00-14:30 UTC Week 2 Thursday |
| Reviewers   | Spell deployment is approved                       | 16:00 UTC Week 2 Thursday       |
| Crafter     | Spell address is published                         | 16:00-16:30 UTC Week 2 Thursday |
| Reviewers   | Spell address is confirmed                         | 16:00-16:30 UTC Week 2 Thursday |
| Governance  | Spell address is received                          | 16:00-16:30 UTC Week 2 Thursday |
| Reviewers   | Spell PR is approved                               | 16:00-16:30 UTC Week 2 Thursday |
| Crafter     | Spell PR is merged                                 | 16:00-16:30 UTC Week 2 Thursday |
| Crafter     | Spell retro is started                             | 16:30 UTC Week 2 Thursday       |

- The deadlines are only meant for better coordination and should not be prioritised over security
- If a delay is expected, responsible party should provide new realistic time estimation
  - A delay in one stage completion shifts deadlines for all subsequent stages to the same amount of hours, unless spell team agrees otherwise

- Set up the spell Signal group after the content and roles have been agreed upon in the existing spell thread in the `#govops` Slack channel
  - [ ] Create the group named `YYYY-MM-DD Spell`
  - [ ] Add both official reviewers
  - IF other team members are involved in the spell
    - [ ] Add them to the group

## Development Stage

* Prepare the `spells-mainnet` checkout
  * [ ] Pull the `master` branch of a trusted local copy of the [`sky-ecosystem/spells-mainnet` repository](https://github.com/sky-ecosystem/spells-mainnet)
    ```bash
    git switch master
    git pull --ff-only origin master
    ```
  * [ ] Create a new branch named `YYYY-MM-DD` using the _initial_ target date of the spell
* Verify and install the Foundry toolkit
  * Failure handling — applies throughout Phases 1–3
    * IF any Foundry setup command below exits nonzero, apply this recovery branch immediately
      * [ ] Stop Foundry setup
      * [ ] Record the failed command and complete output in the spell PR
      * [ ] Diagnose and resolve the failure
      * [ ] IF verification fails after a successful mandatory installation, diagnose the verifier failure, including `PATH`
      * [ ] Rerun the exact failed command
        ```text
        _Insert the complete command output here_
        ```
      * [ ] IF the failure cannot be resolved, notify the spell team
  * Phase 1 — Mandatory release acceptance
    * [ ] Run `make select-foundry`
      ```text
      _Insert the complete selector output here_
      ```
    * [ ] Treat the selected release as the release under review
    * IF there are any published Foundry [security advisories](https://github.com/foundry-rs/foundry/security/advisories) for the release under review
      * For each advisory
        * [ ] Compare its affected version range with the release under review
        * [ ] IF the release is affected or applicability is unclear, review every linked official upstream source
        * [ ] Record the evidence below
          ```text
          Foundry advisory: _Insert URL_
          Affects release under review: Yes / No / Unclear — _Insert rationale_
          Linked official sources: None / _Insert URLs and outcome_
          ```
    * [ ] Use the local `.github/foundry-ci.env` as the reference for the CI-pinned Foundry release and copy its values into the block below
      ```text
      FOUNDRY_RELEASE=vMAJOR.MINOR.PATCH
      FOUNDRY_IGNORE_AGE=0/1
      ```
    * [ ] IF adopting the release under review changes `FOUNDRY_RELEASE` in `.github/foundry-ci.env`, read its complete [release notes](https://github.com/foundry-rs/foundry/releases) and confirm that no breaking change prevents spell building, testing, or deployment
      ```text
      Release notes: _Insert exact release URL_
      Compatibility: Compatible / Incompatible — _Insert rationale_
      ```
    * IF the release under review does not pass the security review or applicable compatibility check
      * [ ] Stop Foundry setup
      * [ ] Notify the spell team that the release under review failed the security review or applicable compatibility check
      * Repeat until the release under review passes the security review and any required compatibility check
        * [ ] Select an exact alternative supported by an official upstream reference
        * [ ] Treat the alternative as the release under review
        * [ ] Repeat the security and applicable compatibility checks above
      * [ ] Post a spell PR comment containing the exact alternative release to install and its upstream reference
        * [ ] IF the alternative is less than 14 days old, include an explicit cooling-period waiver request in the same comment
      * [ ] Obtain explicit approval from both spell reviewers in replies; each reply must name the exact alternative release and state whether the cooling-period waiver is approved or not required
    * [ ] Record the passing selected release or passing explicitly approved alternative as the required release
      ```text
      Required release: vMAJOR.MINOR.PATCH
      ```
  * Phase 2 — CI synchronization
    * [ ] Ensure `FOUNDRY_RELEASE` in `.github/foundry-ci.env` matches the required release, updating it if necessary
    * [ ] IF a cooling-period waiver was approved, ensure `FOUNDRY_IGNORE_AGE` is `1`, updating it if necessary
    * [ ] OTHERWISE, ensure `FOUNDRY_IGNORE_AGE` is `0`, updating it if necessary
    * [ ] Confirm that the `Tests` workflow (`.github/workflows/tests.yaml`) installs and verifies the pinned Foundry release from `.github/foundry-ci.env`
      * [ ] Confirm that the `Load Foundry settings` step reads `.github/foundry-ci.env` before the install step
      * [ ] Confirm that the `Install Foundry` step uses the values from `.github/foundry-ci.env` to run `make install-foundry release="${FOUNDRY_RELEASE}" ignore-age="${FOUNDRY_IGNORE_AGE}"`
      * [ ] Confirm that the `Verify Foundry` step uses the values from `.github/foundry-ci.env` to run `make verify-foundry release="${FOUNDRY_RELEASE}" ignore-age="${FOUNDRY_IGNORE_AGE}"`
  * Phase 3 — Mandatory developer installation and verification
    * [ ] Run `make install-foundry release=vMAJOR.MINOR.PATCH`; IF the required release is less than 14 days old and its cooling-period waiver was approved, include `ignore-age=1`
      ```text
      _Insert the complete installer output here_
      ```
    * [ ] IF the installer reports `Required action: update-path`, apply the printed `PATH` instructions
    * [ ] Run `make verify-foundry release=vMAJOR.MINOR.PATCH`; IF the required release is less than 14 days old and its cooling-period waiver was approved, include `ignore-age=1`
      ```text
      _Insert the complete verifier output here_
      ```
    * [ ] Confirm that the final verifier exits `0` and reports the required release as both desired and installed
* Cleanup previous spell's actions
  * [ ] Check previous pull requests for the cleanup patterns
  * [ ] Delete unused dependencies in the `src/dependencies` folder IF applicable
  * Cleanup `src/test/config.sol`
    * [ ] Set `deployed_spell` to `address(0)`
    * [ ] Set `deployed_spell_created` to `0`
    * [ ] Set `deployed_spell_block` to `0`
    * [ ] IF there are outstanding spells that have not been `cast` yet, add them to `previous_spells`
  * Cleanup `DssSpell.sol`
    * [ ] Remove all definitions except `description`, `officeHours`, `actions`
    * [ ] Remove all actions inside `actions` function
    * [ ] Remove all interface declarations
    * [ ] Keep a comment regarding `Rates`
    * [ ] Replace Exec Doc URL and Exec Hash with `TODO`
  * Cleanup specific tests in `DssSpell.t.sol` that are expected to be used in the future (e.g. `testCollateralIntegrations`, `testNewIlkRegistryValues`, ...)
    * [ ] Do not comment out code
    * [ ] Skip by adding the `skipped` modifier
    * [ ] Add comments to indicate required action (e.g. `// Insert new collateral address`)
    * [ ] Keep all tests that are already skipped (e.g. `testOSMs`, `testMedianizers`)
    * [ ] Remove unused interface declarations
  * Ensure correctness of the cleanup
    * [ ] Run Tests `make test` (or `make test match=<test_name>` to inspect debug traces)
  * [ ] Commit the cleanup (e.g. `git commit -am "Base spell"`)
* SafeHarbor update checks
  * IF SafeHarbor updates are requested in the Exec Sheet
    * [ ] Verify the requested updates against the approved [SafeHarbor Sheet](https://docs.google.com/spreadsheets/d/1e_KOYOeBGaA5EG3Xqco6lOP_a0zV4Vrm3w5-dqFk00U)
      * [ ] Account additions, removals, and scopes match the instructions and their linked sources
      * [ ] Recovery addresses for affected chains match the linked sources
      * [ ] Relevant `Status`, `Chain`, `Address`, and `isFactory` cells have the intended values
  * [ ] Run `make safeharbor-generate` with `ETH_RPC_URL` set to Ethereum mainnet or the intended pre-cast fork, even if no SafeHarbor updates are requested in the Exec Sheet
    * [ ] The command reports no validation warnings
    * [ ] IF validation warnings are reported, stop the crafting process and notify Governance Facilitators
    * [ ] IF SafeHarbor updates are requested in the Exec Sheet, the generated changes exactly match the requested updates, including removals; OTHERWISE, the command reports no updates
* Add comments to the spell based on the relevant [Exec Sheet](https://docs.google.com/spreadsheets/d/1w_z5WpqxzwreCcaveB2Ye1PP5B8QAHDglzyxKHG3CHw)
  * [ ] Copy every _Section text_ from the Exec Sheet as comment to the spell code
  * [ ] Surround the comment by the set of dashes (e.g. `// ----- Section text -----`)
  * [ ] Copy every _Instruction text_ from the Exec Sheet (e.g. `// Instruction text`)
  * [ ] Add newline above every _Instruction text_
  * [ ] Copy every `Reasoning URL` and `Authority URL` from the Exec Sheet as a comment under relevant section or instruction in the spell code (depending on the row the link is present)
  * [ ] For every `Reasoning URL` and `Authority URL`, add prefix derived from the url itself:
    * `// Executive Vote:` if URL starts with `https://vote.sky.money/executive/`
    * `// Poll:` if URL starts with `https://vote.sky.money/polling/` or `https://snapshot.org/` or `https://snapshot.box/`
    * `// Forum:` if URL starts with `https://forum.skyeco.com/`
    * `// MIP:` if URL starts with `https://mips.makerdao.com/mips/details/`
    * `// Atlas:` if URL starts with `https://sky-atlas.io/`
  * [ ] IF an action in the spell doesn't have relevant instruction (e.g.: ChainLog version bump), add the explanation below prefixed with `// Note:`
  * [ ] IF an instruction can not be directly taken, add a comment below prefixed with `// Note:` (e.g.: `// Note: see dao_resolutions variable declared above`)
* Open draft PR
  * [ ] Local tests PASS via `make test`
  * [ ] Push the local changes
  * [ ] Open draft PR on `spells-mainnet` titled `Mainnet spell YYYY-MM-DD` where `YYYY-MM-DD` is the expected target date of the spell
  * [ ] Assign PR to yourself
  * [ ] CI tests PASS
* Add content based on the provided Exec Sheet
  * [ ] Ensure solc version is `0.8.16`
  * [ ] Office hours is `true` IF spell introduces a major change that can affect external parties (e.g.: keepers are affected in case of collateral offboarding), OTHERWISE explicitly set to `false`
  * [ ] Office hours value matches the Exec Sheet, OTHERWISE notify Responsible Governance Facilitator
  * [ ] Add spell actions below every spell instruction according to the Exec Sheet
  * [ ] Ensure spell actions match linked sources (forum posts, polls, MIPs, etc)
  * IF some actions require using interfaces
    * [ ] Prefer using `DssExecLib` actions where possible (to avoid adding interfaces where not required)
    * [ ] Avoid multi-import layout / importing from `Interfaces.sol` (see [issue #69](https://github.com/sky-ecosystem/dss-interfaces/issues/69))
    * [ ] Prefer single import layout (e.g. `import {VatAbstract} from "dss-interfaces/dss/VatAbstract.sol";`)
    * [ ] Use static interfaces IF not present in `dss-interfaces` OR present in `dss-interfaces` but outdated OR only a few function interfaces are needed
  * IF new collateral is onboarded
    * Deploy `Join` contract (check which one is required)
      * [ ] Use [JoinFab](https://github.com/sky-ecosystem/JoinFab) to deploy
      * [ ] Ensure Etherscan Verification
        * [ ] Make sure AGPLv3 is specified and used
        * [ ] IF flatten, consider removing `HEVM` interface artifacts
    * Deploy `Clip` contract
      * [ ] Use [ClipFab](https://github.com/sky-ecosystem/dss-deploy) to deploy
      * [ ] Ensure Etherscan Verification
        * [ ] Make sure AGPLv3 is specified and used
    * Deploy `Calc` contract (check which one is required)
      * [ ] Use [CalcFab](https://github.com/sky-ecosystem/dss-deploy) to deploy
      * [ ] Note: automatically verified on etherscan
    * [ ] Check if oracle deployment is required (e.g. univ3-lp-oracle, new ilk pip, ...) with responsible ecosystem actor
  * IF addresses are used in the spell
    * [ ] Use `immutable` visibility when declaring addresses using `DssExecLib.getChangelogAddress`, OTHERWISE use `constant` for statically defined addresses
    * [ ] Fetch addresses as type `address` and wrap with `Like` suffix interfaces inline (when making calls), EXCEPT where the archive pattern differs from this pattern (e.g. SKY)
    * [ ] Use the [DssExecLib Core Address Helpers](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol) where possible (e.g. `DssExecLib.vat()`)
    * [ ] Do NOT use `govGuard`, `setGlobalStabilityFee`, `setSurplusBuffer`, `setSurplusAuctionAmount` or `tryExecuteStarSpell` (helpers retained in `DssExecLib` v0.1.0 with a usage restriction)
    * [ ] Use `DssExecLib.sky()` to fetch the governance token; do NOT use `DssExecLib.mkr()` for it, as it resolves the `MKR` ChainLog key (the legacy MKR token)
    * [ ] Where addresses are fetched from the ChainLog, the variable name must match the value of the ChainLog key for that address (e.g. `MCD_VAT` rather than `vat`), EXCEPT where the archive pattern differs from this pattern
  * IF new addresses need to be added to the ChainLog
    * [ ] Add new addresses to the ChainLog
    * [ ] Increment ChainLog version, according to the update type
      * Major -> New Vat (++.0.0)
      * Minor -> Core Module (DSS) Update (e.g. Flapper) (0.++.0)
      * Patch -> Collateral addition or addition/modification (0.0.++)
    * [ ] New addresses are added to the `addresses_mainnet.sol`
    * [ ] Deployer addresses are added to `addresses_deployers.sol`
    * [ ] Additions are tested via `testAddedChainlogKeys`
    * [ ] Removals are tested via `testRemovedChainlogKeys`
  * [ ] Adjust system values, collateral values inside `config.sol`
  * IF Dai Savings Rate (`pot.dsr`) or Sky Savings Rate (`susds.ssr`) is updated
    * [ ] Use [`DssExecLib.setDSR(rate, doDrip)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol) or [`DssExecLib.setSSR(rate, doDrip)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol) with `doDrip` set to `true`, OTHERWISE call `PotAbstract(MCD_POT).drip()` or `SUsdsLike(SUSDS).drip()` in the same spell before the change
    * [ ] Comment matches pattern `// Increase DSR by X.XX% from X.XX% to X.XX%` or `// Increase SSR by X.XX% from X.XX% to X.XX%`
    * [ ] Double check that rate match `make rates pct=<pct>` (e.g. pct=0.75, for 0.75%)
  * IF the GSM pause delay (`pause.delay`) is updated
    * [ ] Use [`DssExecLib.setGSMDelay(delay)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
    * [ ] Update `pause_delay` in `config.sol`
  * IF the surplus auction minimum price threshold (`flap.want`) is updated
    * [ ] Use [`DssExecLib.setSurplusAuctionMinPriceThreshold(pct_bps)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol) with the value in basis points (e.g. 98% = 98_00)
    * [ ] Update `flap_want` in `config.sol`
  * IF an ilk's `AutoLine` configuration is updated via `DssExecLib`
    * [ ] IF the ilk is already in `AutoLine` AND only `amount` is being updated, debt ceiling is set via [`DssExecLib.setIlkAutoLineDebtCeiling(ilk, amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
    * [ ] OTHERWISE IF the ilk is already in `AutoLine` AND only `gap`, or `amount` and `gap`, are being updated, parameters are set via [`DssExecLib.setIlkAutoLineParameters(ilk, amount, gap)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol), passing the current value of any parameter that remains unchanged
    * [ ] OTHERWISE IF the ilk is being added to `AutoLine` OR `ttl` is being updated, parameters are set via [`DssExecLib.setIlkAutoLineParameters(ilk, amount, gap, ttl)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol), passing the current value of any parameter that remains unchanged
    * [ ] Each `DssExecLib.setIlkAutoLineDebtCeiling` and `DssExecLib.setIlkAutoLineParameters` call is immediately followed by `DssAutoLineAbstract(MCD_IAM_AUTO_LINE).exec(ilk)`
  * IF the Exec Sheet explicitly requires staged `AutoLine` configuration and live `Vat` debt-ceiling states
    * [ ] `DssAutoLine.setIlk(ilk, line, gap, ttl)` is used directly instead of a `DssExecLib` `AutoLine` setter
    * [ ] `DssAutoLineAbstract(MCD_IAM_AUTO_LINE).exec(ilk)` is called separately at each intended synchronization point
    * [ ] The intended intermediate and final `AutoLine` configuration and live `Vat` debt-ceiling states are documented
  * [ ] IF `dog.ilk.hole` or `vat.ilk.dust` is updated, `hole >= dust` holds after each call
    * [ ] IF both increase for the same `ilk`, `setIlkMaxLiquidationAmount` goes first
    * [ ] IF both decrease for the same `ilk`, `setIlkMinVaultAmount` goes first
  * IF any liquidation-related parameter is updated (`clip.*`, `calc.*`, `dog.ilk.chop`, `vat.ilk.dust` or `spotter.ilk.mat`)
    * [ ] Liquidation penalty must be bigger than the combined keeper incentives (must to be tested via `testGeneral`)
    * [ ] IF `chop` is set to `0`, both `tip` and `chip` must be `0`
    * [ ] IF `dust` is set to `0`, `tip` must be `0`
    * [ ] Auction price must reach oracle price at least 10 minutes before `tail`
    * [ ] Auction price must stay above `cusp` for at least 20 minutes
  * [ ] Ensure every spell variable is declared as public/internal
  * IF SafeHarbor Agreement updates are present
    * [ ] Paste the generated snippet into the spell unchanged, except for formatting; verify every calldata entry and its order match the generated payload
    * [ ] Fetch the Agreement address from the `SAFE_HARBOR_AGREEMENT` Chainlog entry
    * [ ] Use the established archive helper pattern to execute calls in order and revert on any failed call
    * [ ] Confirm `testSafeHarborUpdateSelectors` passes rather than being skipped
  * IF Prime Agent spell is provided
    * [ ] Handover message is shared in the existing spell thread in the `#govops` Slack channel
    * [ ] Handover message includes the spell address, the spell hash and `direct execution: yes / no`
    * [ ] IF `direct execution` is `no`
      * [ ] The Prime Agent spell is plotted using [`DssExecLib.plotStarSpell(XXX_STARGUARD, XXX_SPELL, XXX_SPELL_HASH)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
      * [ ] `XXX` in `XXX_STARGUARD` matches the name of the Prime Agent
      * [ ] `XXX_STARGUARD` is fetched from chainlog
      * [ ] Add a test ensuring the `XXX_SPELL` Prime Agent spell is executable via `StarGuardLike(XXX_STARGUARD).exec()` before `XXX_STARGUARD.maxDelay`
      * [ ] IF a plotted but not yet executed spell is still present in `XXX_STARGUARD`, Governance Facilitators are aware, OTHERWISE notify them
    * [ ] IF `direct execution` is `yes`
      * [ ] The hash is checked via `require(XXX_SPELL.codehash == XXX_SPELL_HASH, "XXX_SPELL/wrong-codehash");` inside Core spell
      * [ ] The Prime Agent spell is executed via [`DssExecLib.executeStarSpell(XXX_PROXY, XXX_SPELL)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
      * [ ] Set `directExecutionEnabled` to `true` for `XXX_SPELL` in `testPrimeAgentSpellExecutions`
      * [ ] `XXX` in `XXX_PROXY` matches the name of the Prime Agent
      * [ ] `XXX_PROXY` is fetched from chainlog
  * IF a plotted Prime Agent spell is cancelled
    * [ ] `XXX` in `XXX_STARGUARD` matches the name of the Prime Agent
    * [ ] `XXX_STARGUARD` is fetched from chainlog
    * [ ] At the fork block, `spellData` on `XXX_STARGUARD` holds the spell to cancel
    * [ ] The cancellation is executed via [`DssExecLib.dropStarSpell(XXX_STARGUARD)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
    * [ ] Add a test asserting `spellData.addr == address(0)` and `prob() == false` on `XXX_STARGUARD` after the cast
  * IF `DAI` surplus buffer transfer is present
    * [ ] The transfer is executed via [`DssExecLib.sendPaymentFromSurplusBuffer(JOIN, RECIPIENT, AMOUNT)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol), with `JOIN` being `DssExecLib.daiJoin()` and `AMOUNT` in whole token units
  * IF `USDS` surplus buffer transfer is present
    * [ ] The transfer is executed via [`DssExecLib.sendPaymentFromSurplusBuffer(JOIN, RECIPIENT, AMOUNT)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol), with `JOIN` being `DssExecLib.usdsJoin()` and `AMOUNT` in whole token units
  * IF `SUBPROXY_METHODS` transfers are present
    * [ ] Each transfer is executed via `SubProxyLike(XXX_SUBPROXY).exec(SUBPROXY_METHODS, abi.encodeWithSelector(SubProxyMethodsLike.transfer.selector, TOKEN, RECIPIENT, AMOUNT));`
* Add specific tests in `DssSpell.t.sol` to have sufficient test coverage for every spell action
  * [ ] Test new collaterals
  * [ ] Test new ilk registry values
  * [ ] Test new ChainLog values
  * [ ] Test DAI/USDS/SKY/SPK streams and payments, lerps
  * [ ] Test the sum of all DAI/USDS/SKY/SPK payments matches the Exec Sheet
  * [ ] Test Dai Savings Rate and Sky Savings Rate changes (resulting `pot.dsr()` and `susds.ssr()`)
* Run tests via `make test` (or `make test match=<test_name>` to inspect debug traces)
  * [ ] Ensure good coverage (every spell action is tested)
  * [ ] Ensure every test function is declared as `public`
  * [ ] IF the test needs to run, it MUST NOT have the `skipped` modifier; OTHERWISE, it MUST have the `skipped` modifier
  * IF a new module is initialized via the spell, the tests must include
    * [ ] Sanity checks of the constructor arguments
    * [ ] Sanity checks of all values added/updated by the spell function
    * [ ] End-to-end "happy path" interaction with the module
  * [ ] Tests PASS via `make test`
* IF `TODO` comments are added to the spell or tests (other than the Exec Doc URL / Exec Hash placeholders)
  * [ ] Each `TODO` states the prerequisite for its removal (e.g. `// TODO: remove once <X> is enabled`)
  * [ ] Each `TODO` describes or references the relevant context
* [ ] Ensure `DssExecLib` address used in current spell (`libraries` inside `foundry.toml`) matches `dss-exec-lib` [Latest Release Tag](https://github.com/sky-ecosystem/dss-exec-lib/releases/latest)
* [ ] Push committed content to already opened PR
* [ ] Make sure CI PASS
* [ ] Mark PR as "ready for review" and add reviewers
* [ ] Notify reviewers (e.g. "the spell is ready for review")
* [ ] Schedule sync call for Week 2 Thursday.

## Pre-Deployment Stage

* [ ] Wait until the Exec Doc is merged
* Exec Doc checks
  * [ ] Check that every action in the spell code is present in the Exec Doc
  * [ ] Check that every action in the Exec Doc is present in the spell code
  * [ ] Office hours value in the Exec Doc matches the spell; IF the value is omitted from the Exec Doc, treat it as `false`
  * [ ] Sum of all payments in the Exec Doc matches the tests
* Exec Doc Hash
  * [ ] Run `make exec-hash date=YYYY-MM-DD` and update spell code accordingly
  * [ ] Make sure generated hash matches with the hash provided from Governance Facilitator, OTHERWISE notify Responsible Governance Facilitator
  * [ ] Ensure that executive vote file name and date is correct
  * [ ] [executive-votes](https://github.com/sky-ecosystem/executive-votes) repo commit hash corresponds to the latest change
  * [ ] Raw GitHub URL is correct
  * [ ] Ensure the URL uses commit hash that introduced last change to the Exec Doc, NOT merge commit 
    * [ ] IF there is no local copy of [`sky-ecosystem/executive-votes` GitHub repo](https://github.com/sky-ecosystem/executive-votes), run:
      ```
      git clone https://github.com/sky-ecosystem/executive-votes
      ```
    * [ ] OTHERWISE, ensure it is pointing to the latest commit on main:
      ```
      git switch main && git pull origin main
      ```
    * [ ] Get the latest commit hash for the exec doc:
      ```
      git log --pretty=oneline -1 -- "<LOCAL_PATH_TO_EXEC_DOC>"
      ```
  * [ ] Exec hash is correct (use `cast keccak -- "$(curl '$URL' -o - 2>/dev/null)"` where `wget` doesn't work)
  * [ ] Ensure `description` date in `DssSpell.sol` matches target date inside Exec Doc
* Octane Review
  * [ ] Find the most recent "Sky Ecosystem: Spells mainnet" Octane analysis from [projects page](https://app.octane.security/projects) OR check report from [project link](https://app.octane.security/projects/p/fa7414c7-d44a-4a2d-b767-2ed7462547a5/)
  * [ ] On the spell PR branch, find the latest commit that changes a file in the analysis scope (`src/DssSpell.sol` or `src/dependencies`)
    ```
    git log -1 --format=%H -- src/DssSpell.sol src/dependencies
    ```
    ```
    Latest in-scope commit: _Insert commit hash_
    ```
  * [ ] IF no "Sky Ecosystem: Spells mainnet" Octane analysis exists on the latest in-scope commit or a later commit in the spell PR, trigger a new analysis
    * [ ] Ensure the project scope is standardized to only include:
      * [ ] `src/DssSpell.sol`
      * [ ] IF `src/dependencies` is present, every file under the directory
      * [ ] No other files are included
    * [ ] Select the correct Pull Request
    * [ ] Run "PR-only" PR analysis mode
  * [ ] Use the most recent analysis for the review
    ```
    Analysis number: _Insert analysis number used_ 
    Commit hash analysis ran against: _Insert commit hash used for analysis_ 
    ```
  * [ ] Ensure the analysis above ran against the latest in-scope commit or a later commit in the spell PR
  * [ ] Thoroughly inspect the project settings for signs of manipulation
    * [ ] Project type, target, and languages are correctly set as "Smart Contracts" and "Solidity"
    * [ ] Project name is correctly set
    * [ ] Dependency installation is enabled
  * [ ] Ensure every contract listed in on-chain dependencies has its source and ABI fetched from the correct chain
    * [ ] IF any contract has an unverified source, investigate the address (e.g. the source cannot be verified as the address is an EOA)
    * [ ] IF any contract has its source skipped or its selected chain does not match the chain it is deployed on, select the correct chain for each contract -> save -> rerun the analysis
  * [ ] Thoroughly inspect the analysis settings for signs of manipulation
    * [ ] Repository name and PR number are correctly set
    * [ ] Branch name is set to "master"
  * [ ] Thoroughly inspect the analysis scope for signs of manipulation
    * [ ] Scope of the current analysis is set to `Targeted review` and only includes:
      * [ ] `src/DssSpell.sol`
      * [ ] IF `src/dependencies` is present, every file under the directory
      * [ ] No other files are included
  * [ ] IF any malicious or unexpected setting is found, including any configuration not listed above, address it, re-run the analysis, and redo the "Octane Review" section
    * [ ] IF it cannot be addressed, raise it to the current spell group
  * [ ] Ensure no filters are applied to the analysis results
  * [ ] Once the Octane analysis is finished on the latest in-scope commit or a later commit in the spell PR, review every finding and either resolve it or mark it as acknowledged with a classification and reasoning
    * [ ] IF any blocking issue was found, raise it to the current spell group
    * [ ] IF any findings were addressed in the PR, the commit of the change should be added in the comment
  * [ ] LIST every analysis reviewed for this spell PR (including analyses from previous rounds)
    - Analysis number (commit hash)
  * [ ] Notify reviewers once the final analysis review is complete by providing the vulnerabilities-view URL of every analysis reviewed for this spell PR using:
  `https://app.octane.security/projects/p/fa7414c7-d44a-4a2d-b767-2ed7462547a5/analysis/<ANALYSIS_NUMBER>/vulnerabilities?visibility=ALL`
* [ ] Make sure all review comments are either addressed or explicitly answered
* [ ] Make sure all items in the Exec Sheet are confirmed, OTHERWISE notify Responsible Governance Facilitator
* SafeHarbor pre-deployment check
  * [ ] Run `make safeharbor-test-spell` with `ETH_RPC_URL` set to Ethereum mainnet, even if the spell contains no SafeHarbor updates
    * [ ] The command passes with no SafeHarbor updates or validation warnings
    * [ ] The command exit code is `0`
    * [ ] The reported commit matches the latest spell commit in the PR
    * [ ] IF validation warnings are reported, stop the crafting process and notify Governance Facilitators
* [ ] Notify the reviewers (e.g. "Exec Hash is added, reviews are addressed")
* [ ] IF a PR update changes the spell source, its dependencies, or its build configuration, redo the "Octane Review" section above

## Deployment Stage

* [ ] Before deploying, ensure both official reviewers have posted "good to deploy" comments (containing local tests) for the current pre-deployment commit
* Pre-deploy setup and checks (currently via Foundry)
  * Set local environment variables
    * [ ] Avoid using the same deployer for different chains (to avoid deploying contracts with the same address but different source code)
    * [ ] Avoid saving the values to the shell history (e.g. prefer a script or dynamically provided values `VAR=$(cat var.txt)`)
    * [ ] `ETH_RPC_URL` - an Ethereum Mainnet RPC URL
    * [ ] `ETH_KEYSTORE` - a location to the keystore file, e.g. `~/.foundry/keystores/deploy`
    * [ ] `ETHERSCAN_API_KEY` - an Etherscan API key for spell verification
  * Check local env
    * [ ] `cast wallet address --keystore $ETH_KEYSTORE` shows the deployer address
    * [ ] `cast chain-id` shows `1` for Mainnet
* Verify the CI-pinned Foundry release
  * [ ] Copy the current Foundry settings from the local `.github/foundry-ci.env`
    ```text
    FOUNDRY_RELEASE=vMAJOR.MINOR.PATCH
    FOUNDRY_IGNORE_AGE=0/1
    ```
  * [ ] Confirm that the `Verify Foundry` step in the `Tests` workflow (`.github/workflows/tests.yaml`) passes the `FOUNDRY_RELEASE` and `FOUNDRY_IGNORE_AGE` values loaded from `.github/foundry-ci.env` to `make verify-foundry`
  * [ ] Run `make verify-foundry release=vMAJOR.MINOR.PATCH ignore-age=0/1` locally with the exact values recorded from `.github/foundry-ci.env` above
    ```text
    _Insert the complete verifier output here_
    ```
  * [ ] Confirm that the verifier exits `0` and reports the recorded `FOUNDRY_RELEASE` as both the desired and installed release
* Deploy spell on mainnet
  * [ ] `make deploy`
  * Ensure `src/test/config.sol` is edited correctly
    * [ ] `deployed_spell: address(<deployed_spell_address>)`
    * [ ] `deployed_spell_created: <timestamp>`
    * [ ] `deployed_spell_block: <block number>`
    * [ ] validate the above values via `make deploy-info tx=<tx_hash>`
  * [ ] Ensure spell is verified on etherscan
  * [ ] Ensure local tests PASS against deployed spell run via the deploy script
  * [ ] Push auto-generated `add deployed spell info` commit
* Cast spell on a newly created Tenderly Testnet
  * [ ] Create testnet and cast deployed spell there using `make cast-on-tenderly spell=0x...` command
  * [ ] Check that returned `public explorer url` is publicly accessible (e.g. using incognito browser mode)
  * [ ] IF `cast-on-tenderly` command is executed several times for the same spell, delete all testnets of the same name except the last one
* SafeHarbor Agreement post-cast reconciliation
  * [ ] Run `make safeharbor-verify` with `ETH_RPC_URL` set to the Testnet RPC, even if the spell contains no SafeHarbor updates
    * [ ] The Agreement matches the approved Sheet with no updates or validation warnings
    * [ ] IF validation warnings are reported, stop the crafting process and notify Governance Facilitators
* Archive the spell using the Target Date from the Exec Doc
  * [ ] IF archiving a regular spell, run `make archive-spell` for the current date or `make archive-spell date="YYYY-MM-DD"` for a specific date
  * [ ] OTHERWISE, for an out-of-schedule spell, run `make archive-spell date="YYYY-MM-DD-oos"`
* [ ] Commit & push changes for review
* [ ] Wait for CI to PASS
* [ ] Post a comment inside the PR containing:
  * The exact Foundry verification command run before deployment, with its release and age-waiver arguments matching CI
  * The complete verifier output
  * Confirmation that the verifier exited `0`
  * Confirmation that the desired and installed releases match `FOUNDRY_RELEASE` in `.github/foundry-ci.env`
  * A link to the deployed spell
  * A link to the created Tenderly Testnet
* [ ] Notify the reviewers (e.g. "the spell was deployed")
* [ ] IF everything is on track, the sync call can be cancelled with agreement from the spell team

## Handover and Merge Stage

* [ ] Wait for explicit "good to handover" comments from both official reviewers confirming the deployment information
* Communicate deployed address to governance
  * [ ] Write a message with Deployed Address in the [Sky Core Executive Vote Address Handover Thread](https://forum.skyeco.com/t/sky-core-executive-vote-address-handover-thread/27995)
  * [ ] Wait until both spell reviewers confirm the spell address in the Handover Thread
  * [ ] Tag Responsible Governance Facilitator in the existing spell thread in the `#govops` Slack channel with the link to the handover message
  * [ ] Wait until Responsible Governance Facilitator confirms handover in the Handover Thread
* IF there are remaining Spell Crafter-related fields in the Exec Sheet and the crafter is responsible for updating them
  * [ ] Fill the remaining fields
* Pre-Merge target branch pull attack checks
  * IF within last THREE commits (or last 6 weeks) spells-mainnet repo contains a maintenance PR
    * [ ] Ensure the PR actions match description and look safe
    * [ ] Ensure the PR did not modify files unrelated to name / description
    * IF the PR modified test or deploy scripts (including CI)
      * [ ] Run old test script to ensure results are the same
      * [ ] IF results different, flag with Governance Facilitators
      * [ ] Obtain approval of the safety of the new script from both Spell Reviewers
    * IF the PR modified `DssExecLib` address inside `foundry.toml`
      * [ ] Obtain approval of the safety of the new address from Spell Reviewers
      * [ ] Obtain approval of the safety of the new address from Governance Facilitators
* [ ] Squash & Merge

## Next Steps
* [ ] Initiate spell retrospective (inside the existing spell thread in the `#govops` Slack channel)
  * Collect any problems noticed during the spell, propose concrete improvements to make it constructive
  * Prefix your message with `Initiating retro:` for clarity
  * IF there is nothing to discuss, post `Initiating retro: nothing to discuss from my side`
* IF [`MegaPoker`-related](https://github.com/sky-ecosystem/megapoker/blob/master/src/MegaPoker.sol) updates are present in the spell (oracles are replaced, collaterals are onboarded or offboarded, etc)
  * [ ] Inform EA responsible for maintaining `MegaPoker` contract
  * Ensure `MegaPoker` contract is updated
    * [ ] Coordinate with EA responsible for maintaining `MegaPoker` and TechOps
    * [ ] Previous code patterns are followed
    * [ ] MegaPoker changes are reviewed & approved
    * [ ] CI & local tests PASS
    * [ ] New `MegaPoker` contract is deployed
    * [ ] New deployed `MegaPoker` contract address is handed to TechOps
    * [ ] New deployed `Megapoker` contract address is updated in the README
* IF new collateral is onboarded
  * [ ] Ensure keeper support for new onboarded collateral with TechOps
* IF new Lerp is added
  * [ ] Ensure keeper support (to call `tall` daily) via [dss-cron](https://github.com/sky-ecosystem/dss-cron)
