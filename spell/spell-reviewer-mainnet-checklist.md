# Mainnet Executive Spell Review Checklist

Repo: https://github.com/sky-ecosystem/spells-mainnet

[General guidelines](./general-guideline.md)

## Development Stage

* Prepare the `spells-mainnet` checkout
  * [ ] Checkout the spell PR from a trusted local copy of the [`sky-ecosystem/spells-mainnet` repository](https://github.com/sky-ecosystem/spells-mainnet)
    ```bash
    gh pr checkout PR_NUMBER
    ```
* [ ] Before running any Foundry setup command, inspect the spell PR diff and confirm that it contains no Foundry setup code changes. Pin changes in `.github/foundry-ci.env` are allowed.
  * IF the spell PR changes `Makefile` or any repository-controlled file loaded or executed by a Foundry setup target, including files under `scripts/setup-foundry/`
    * [ ] Ask the spell team to move the Foundry setup changes to a separate maintenance PR
    * [ ] Resume only after the maintenance PR is merged and the spell PR is updated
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
    * [ ] Copy the workflow-level Foundry settings from the checked-out spell PR's `.github/foundry-ci.env` into the block below
      ```text
      FOUNDRY_RELEASE=vMAJOR.MINOR.PATCH
      FOUNDRY_IGNORE_AGE=0/1
      ```
    * [ ] IF the spell PR changes `FOUNDRY_RELEASE`, read the release under review's complete [release notes](https://github.com/foundry-rs/foundry/releases) and confirm that no breaking change prevents spell building, testing, or deployment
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
      * [ ] Review the crafter's alternative-release comment and confirm that it identifies the passing alternative reviewed above, cites its supporting official upstream reference, and requests a cooling-period waiver IF AND ONLY IF the alternative is less than 14 days old
      * [ ] IF the comment does not match the passing alternative, upstream reference, or applicable cooling-period waiver requirement, stop approval and notify the spell team
      * IF the comment matches
        * [ ] IF the alternative is less than 14 days old, reply using `Approved alternative Foundry release: vMAJOR.MINOR.PATCH; cooling-period waiver: approved.`
        * [ ] OTHERWISE, reply using `Approved alternative Foundry release: vMAJOR.MINOR.PATCH; cooling-period waiver: not required.`
      * [ ] Confirm that the other spell reviewer replied with equivalent approval naming the same release and waiver outcome
    * [ ] Record the passing selected release or passing explicitly approved alternative as the required release
      ```text
      Required release: vMAJOR.MINOR.PATCH
      ```
  * Phase 2 — Independent CI synchronization review
    * [ ] Confirm that `FOUNDRY_RELEASE` in `.github/foundry-ci.env` matches the required release
    * [ ] IF a cooling-period waiver was approved, confirm that `FOUNDRY_IGNORE_AGE` is `1`
    * [ ] OTHERWISE, confirm that `FOUNDRY_IGNORE_AGE` is `0`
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
* Preparation
  * [ ] Exec Sheet for the specified date is found in the ["Executive Vote Implementation Process" google sheet](https://docs.google.com/spreadsheets/d/1w_z5WpqxzwreCcaveB2Ye1PP5B8QAHDglzyxKHG3CHw)
    _Insert URL to the specific sheet here_
  * [ ] Using Exec Sheet URL from the above, read spell instructions from the Exec Sheet and list them below
    _List all instructions announced in the Exec Sheet_
* Base checks
  * [ ] Current solc version `0.8.16`
  * [ ] Office hours is `true` IF spell introduces a major change that can affect external parties (e.g.: keepers are affected in case of collateral offboarding) OTHERWISE explicitly set to `false`
  * [ ] Office hours value matches the Exec Sheet
  * [ ] 30 days spell expiry set in the constructor (`block.timestamp + 30 days`)
* SafeHarbor update checks
  * IF SafeHarbor updates are requested in the Exec Sheet
    * [ ] Independently verify the requested updates against the approved [SafeHarbor Sheet](https://docs.google.com/spreadsheets/d/1e_KOYOeBGaA5EG3Xqco6lOP_a0zV4Vrm3w5-dqFk00U)
      * [ ] Account additions, removals, and scopes match the instructions and their linked sources
      * [ ] Recovery addresses for affected chains match the linked sources
      * [ ] Relevant `Status`, `Chain`, `Address`, and `isFactory` cells have the intended values
  * [ ] Run `make safeharbor-generate` with `ETH_RPC_URL` set to Ethereum mainnet or the intended pre-cast fork, even if no SafeHarbor updates are requested in the Exec Sheet
    * [ ] The command reports no validation warnings
    * [ ] IF validation warnings are reported, stop the review process and notify Governance Facilitators
    * [ ] IF SafeHarbor updates are requested in the Exec Sheet, the generated changes exactly match the requested updates, including removals; OTHERWISE, the command reports no updates
* Spell description
  * [ ] Description follows the format `TARGET_DATE MakerDAO Executive Spell | Hash: EXEC_DOC_HASH`
  * [ ] `TARGET_DATE` in the description matches the target date
  * [ ] Accompanying comment above spell description follows the format `// Hash: cast keccak -- "$(wget 'EXEC_DOC_URL' -q -O - 2>/dev/null)"`
* Comments inside the spell
  * [ ] Every _Section text_ from the Exec Sheet is copied to the spell code as a comment surrounded by the set of dashes (E.g. `// ----- Section text -----`)
  * [ ] Every _Instruction text_ from the Exec Sheet is copied to the spell code as `// Instruction text`
  * [ ] Every _Instruction text_ have newline above it
  * [ ] IF an instruction can not be taken, it should have explanation under the instruction prefixed with `// Note:` (e.g.: `// Note: Payments are skipped on goerli`)
  * [ ] IF action in the spell doesn't have relevant instruction (e.g.: `chainlog` version bump), the necessity of it is explained in the comment above prefixed with `// Note:`
  * Every proof url from the Exec Sheet, such as `Reasoning URL` and `Authority URL`:
    * [ ] Is present in the spell code under relevant section or instruction (depending on which row the url is present)
    * [ ] Has the `https` scheme
    * [ ] Has prefix derived from the url itself
      * `// Executive Vote:` if URL starts with `https://vote.sky.money/executive/`
      * `// Poll:` if URL starts with `https://vote.sky.money/polling/` or `https://snapshot.org/` or `https://snapshot.box/`
      * `// Forum:` if URL starts with `https://forum.skyeco.com/`
      * `// MIP:` if URL starts with `https://mips.makerdao.com/mips/details/`
      * `// Atlas:` if URL starts with `https://sky-atlas.io/`
* Dependency checks
  * [ ] Reinstall libraries by running `rm -rf ./lib && git submodule update --init --recursive`
    ```bash
    Insert checked out submodule paths here
    ```
  * [ ] IF submodule upgrades are present, make sure `dss-exec-lib` is synced as well
  * [ ] git submodule hash of `dss-exec-lib` (run `git submodule status`) matches the [latest release version](https://github.com/sky-ecosystem/dss-exec-lib/releases) or newer
  * [ ] `dss-interfaces` library used inside `lib/dss-exec-lib` matches submodule used inside `lib/dss-test`
* IF interfaces are present in the spell
  * Interfaces imported from `dss-interfaces`
    * [ ] No unused `dss-interfaces`
    * [ ] Only single import layout is used (e.g. `import {VatAbstract} from "dss-interfaces/dss/VatAbstract.sol";`)
  * Static Interfaces
    * [ ] No unused static interfaces
    * [ ] Declared static interface not present in the `dss-interfaces`, OTHERWISE should be imported from there
    * [ ] Interface matches deployed contract using `cast interface <contract_address>` command
    * [ ] Interface naming style should match with `Like` suffix (e.g. `VatLike`)
      * EXCEPTION: [known interface naming exceptions](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
    * [ ] Each static interface declare only functions actually used in the spell code
* IF variable declarations are present in the spell
  * IF precision units are present
    * [ ] Precision units used in the spell match their defined values:
      * `WAD = 10 ** 18`
      * `RAY = 10 ** 27`
      * `RAD = 10 ** 45`
    * [ ] Precision units match with [Numerical Ranges](https://github.com/sky-ecosystem/dss/wiki/Numerical-Ranges#notation)
    * [ ] Each variable visibility is declared as `internal`
    * [ ] Each variable state mutability is declared as `constant`
  * IF math units are present
    * [ ] Match their defined values:
      * `HUNDRED  = 10 ** 2`
      * `THOUSAND = 10 ** 3`
      * `MILLION  = 10 ** 6`
      * `BILLION  = 10 ** 9`
    * [ ] Match with [config](https://github.com/sky-ecosystem/spells-mainnet/blob/master/src/test/config.sol)
    * [ ] Each variable visibility is declared as `internal`
    * [ ] Each variable state mutability is declared as `constant`
  * IF rates are present
    * [ ] Rates match generated locally via `make rates pct=<pct>` (e.g. pct=0.75, for 0.75%)
    * [ ] Rates match [IPFS](https://ipfs.io/ipfs/QmVp4mhhbwWGTfbh2BzwQB9eiBrQBKiqcPRZCaAxNUaar6) document
    * [ ] Rate variable name conforms to `X_PT_Y_Z_PCT_RATE` (e.g. `ZERO_PT_SEVEN_FIVE_PCT_RATE` for 0.75%)
    * [ ] Rate variable visibility declared as `internal`
    * [ ] Rate variable state mutability declared as `constant`
    * [ ] Rates are defined in the ascending order (from smallest to largest)
  * IF timestamps are present
    * [ ] Comment above timestamp states full date including `UTC` timezone
    * [ ] Timestamp [converts](https://www.epochconverter.com/) back to the correct date
    * [ ] Timestamp [converts](https://www.epochconverter.com/) back to the `UTC` timezone
    * [ ] Variable naming matches `MMM_DD_YYYY` (e.g. `JAN_01_2023` for 2023-01-01)
    * [ ] Time of day makes logical sense in the context of timestamp usage (i.e. `23:59:59 UTC` for the final day of something, `00:00:00 UTC` for the first day of something)
    * [ ] Each variable visibility is declared as `internal`
    * [ ] Each variable state mutability is declared as `constant`
* IF new Ethereum mainnet contracts (not yet on chainlog or new to chainlog) are present in the spell, LIST each contract:
  * `CONTRACT_NAME`, LINK_TO_THE_DEPLOYED_CONTRACT, LINK_TO_GITHUB_SOURCE
    * [ ] Source code is verified on etherscan
    * [ ] Compilation optimizations match deployment settings defined in the source code repo
    * [ ] `GNU AGPLv3` license
    * [ ] Every protocol-related constructor argument matches chainlog (e.g. `vat`, `dai`, `dog`, ...)
    * IF the new contract has a concept of `wards` or access control
      * [ ] LIST every address granted access, from both the events emitted since deployment (e.g. via a block explorer or `cast logs`) and the assignments in the constructor
        _List all addresses granted access here_
      * [ ] Ensure `PAUSE_PROXY` currently holds the admin access (e.g. `wards(PAUSE_PROXY)` is `1`)
      * [ ] Ensure every other listed address, including the deployer, currently holds no access (e.g. `wards(addr)` is `0`)
    * [ ] Source code matches corresponding audited GitHub source code (e.g. diff check via `git diff --no-index etherscan.sol github.sol`)
      * [ ] IF source code was audited, LIST audit links on the auditor's website
        * AUDITOR, AUDIT_URL
      * [ ] IF source code was not audited, there is a clear explanation that was agreed upon by governance beforehand (e.g. reusing unaudited contracts with lots of Lindy effect).
    * [ ] Deployer address is included in `addresses_deployers.sol`
* IF new L2 contracts are present in the spell, LIST each contract:
  * [CHAIN_NAME] `CONTRACT_NAME`, LINK_TO_THE_DEPLOYED_CONTRACT, LINK_TO_GITHUB_SOURCE
    * [ ] Source code is verified on the primary block explorer for this chain
    * [ ] Compilation optimizations match deployment settings defined in the source code repo
    * [ ] `GNU AGPLv3` license
    * IF the new contract has a concept of `wards` or access control
      * [ ] LIST every address granted access, from both the events emitted since deployment (e.g. via a block explorer or `cast logs`) and the assignments in the constructor
        _List all addresses granted access here_
      * [ ] Ensure the admin address for the chain currently holds the admin access (e.g. `wards(L2_GOV_RELAY)` is `1`)
      * [ ] Ensure every other listed address, including the deployer, currently holds no access (e.g. `wards(addr)` is `0`)
    * [ ] Source code matches corresponding audited GitHub source code (e.g. diff check via `git diff --no-index etherscan.sol github.sol`)
      * [ ] IF source code was audited, LIST audit links on the auditor's website
        * AUDITOR, AUDIT_URL
      * [ ] IF source code was not audited, there is a clear explanation that was agreed upon by governance beforehand (e.g. reusing unaudited contracts with lots of Lindy effect).
    * [ ] Contract address is included in `addresses_[CHAIN_NAME].sol`
* IF core system parameter changes are present in the instructions
  * IF stability fee (`jug.ilk.duty`) is updated
    * [ ] ([`DssExecLib.setIlkStabilityFee(ilk, rate, doDrip)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
    * [ ] Comment matches pattern `// Increase ILK-A Stability Fee by X.XX% from X.XX% to X.XX%`
  * IF Dai Savings Rate (`pot.dsr`) is updated
    * [ ] ([`DssExecLib.setDSR(rate, doDrip)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
    * [ ] `doDrip` is `true`, OTHERWISE `PotAbstract(MCD_POT).drip()` is called in the same spell before the change
    * [ ] Comment matches pattern `// Increase DSR by X.XX% from X.XX% to X.XX%`
    * [ ] Double check that rate match `make rates pct=<pct>` (e.g. pct=0.75, for 0.75%)
    * [ ] Double check that rate match [IPFS](https://ipfs.io/ipfs/QmVp4mhhbwWGTfbh2BzwQB9eiBrQBKiqcPRZCaAxNUaar6) document
  * IF Sky Savings Rate (`susds.ssr`) is updated
    * [ ] ([`DssExecLib.setSSR(rate, doDrip)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
    * [ ] `doDrip` is `true`, OTHERWISE `SUsdsLike(SUSDS).drip()` is called in the same spell before the change
    * [ ] Comment matches pattern `// Increase SSR by X.XX% from X.XX% to X.XX%`
    * [ ] Double check that rate match `make rates pct=<pct>` (e.g. pct=0.75, for 0.75%)
    * [ ] Double check that rate match [IPFS](https://ipfs.io/ipfs/QmVp4mhhbwWGTfbh2BzwQB9eiBrQBKiqcPRZCaAxNUaar6) document
    * [ ] The resulting `susds.ssr()` is asserted in a spell-specific test
  * IF the GSM pause delay (`pause.delay`) is updated
    * [ ] ([`DssExecLib.setGSMDelay(delay)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
    * [ ] `pause_delay` in `config.sol` is updated and tested via `testGeneral`
  * IF the surplus auction minimum price threshold (`flap.want`) is updated
    * [ ] ([`DssExecLib.setSurplusAuctionMinPriceThreshold(pct_bps)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used, with the value in basis points (e.g. 98% = 98_00)
    * [ ] `flap_want` in `config.sol` is updated and tested via `testGeneral`
  * [ ] IF `spotter.ilk.mat` is updated, ([`DssExecLib.setIlkLiquidationRatio(ilk, pct_bps)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `dog.ilk.hole` is updated, ([`DssExecLib.setIlkMaxLiquidationAmount(ilk, amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `vat.ilk.dust` is updated, ([`DssExecLib.setIlkMinVaultAmount(ilk, amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `dog.ilk.hole` or `vat.ilk.dust` is updated, `hole >= dust` holds after each call (the setters revert otherwise)
    * [ ] IF both increase for the same `ilk`, `setIlkMaxLiquidationAmount` goes first
    * [ ] IF both decrease for the same `ilk`, `setIlkMinVaultAmount` goes first
  * [ ] IF `dog.ilk.chop` is updated, ([`DssExecLib.setIlkLiquidationPenalty(ilk, pct_bps)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `clip.buf` is updated, ([`DssExecLib.setStartingPriceMultiplicativeFactor(ilk, pct_bps)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `clipperMom.clip.tolerance` is updated, ([`DssExecLib.setLiquidationBreakerPriceTolerance(clip, pct_bps)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `clip.tail` is updated, ([`DssExecLib.setAuctionTimeBeforeReset(ilk, duration)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `clip.cusp` is updated, ([`DssExecLib.setAuctionPermittedDrop(ilk, pct_bps)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `clip.chip` is updated, ([`DssExecLib.setKeeperIncentivePercent(ilk, pct_bps)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `clip.tip` is updated, ([`DssExecLib.setKeeperIncentiveFlatRate(ilk, amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `calc.tau` is updated, ([`DssExecLib.setLinearDecrease(calc, duration)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)) is used
  * [ ] IF `calc.cut` or `calc.step` are updated, [`DssExecLib.setStairstepExponentialDecrease(calc, duration, pct_bps)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol) is used
  * IF any liquidation-related parameter is updated (`clip.*`, `calc.*`, `dog.ilk.chop`, `vat.ilk.dust` or `spotter.ilk.mat`)
    * [ ] Liquidation penalty must be bigger than the combined keeper incentives (must to be tested via `testGeneral`)
    * [ ] IF `chop` is set to `0`, both `tip` and `chip` must be `0`
    * [ ] IF `dust` is set to `0`, `tip` must be `0`
    * [ ] Auction price must reach oracle price at least 10 minutes before `tail`
    * [ ] Auction price must stay above `cusp` for at least 20 minutes
* IF debt ceiling or `AutoLine` configuration changes are present in the instructions
  * IF adjusted collateral type (`ilk`) have [AutoLine](https://github.com/sky-ecosystem/dss-auto-line/tree/master) enabled (`MCD_IAM_AUTO_LINE`)
    * IF collateral debt ceiling requested to be `0`
      * [ ] Collateral is removed from AutoLine (`MCD_IAM_AUTO_LINE`) via [`DssExecLib.removeIlkFromAutoLine(ilk)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
      * [ ] The instruction to remove from AutoLine (`MCD_IAM_AUTO_LINE`) is present in the Exec Sheet
      * [ ] Collateral debt ceiling is set to `0` via [`DssExecLib.setIlkDebtCeiling(ilk, amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
      * [ ] Global debt ceiling (`vat.Line`) is updated accordingly, UNLESS specifically instructed not to
  * IF an ilk's `AutoLine` configuration is updated via `DssExecLib`
    * [ ] IF the ilk is already in `AutoLine` AND only `amount` is being updated, debt ceiling is set via [`DssExecLib.setIlkAutoLineDebtCeiling(ilk, amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
    * [ ] OTHERWISE IF the ilk is already in `AutoLine` AND only `gap`, or `amount` and `gap`, are being updated, parameters are set via [`DssExecLib.setIlkAutoLineParameters(ilk, amount, gap)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol), passing the current value of any parameter that remains unchanged
    * [ ] OTHERWISE IF the ilk is being added to `AutoLine` OR `ttl` is being updated, parameters are set via [`DssExecLib.setIlkAutoLineParameters(ilk, amount, gap, ttl)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol), passing the current value of any parameter that remains unchanged
    * [ ] Each `DssExecLib` `AutoLine` setter call is immediately followed by `DssAutoLineAbstract(MCD_IAM_AUTO_LINE).exec(ilk)`
    * [ ] `AutoLine` values are tested via `testGeneral`
    * [ ] `exec` calls are tested via `testAutoLineExecAfterEverySetIlkCall`
  * IF the Exec Sheet explicitly requires staged `AutoLine` configuration and live `Vat` debt-ceiling states
    * [ ] `DssAutoLine.setIlk(ilk, line, gap, ttl)` is used directly instead of a `DssExecLib` `AutoLine` setter
    * [ ] `DssAutoLineAbstract(MCD_IAM_AUTO_LINE).exec(ilk)` is called separately at each intended synchronization point
    * [ ] `AutoLine` values are tested via `testGeneral`
    * [ ] `exec` calls are tested via `testAutoLineExecAfterEverySetIlkCall`
  * IF collateral debt ceiling (`vat.ilk.line`) is updated directly rather than through `AutoLine`
    * [ ] Collateral type (`ilk`) have [`AutoLine`](https://github.com/sky-ecosystem/dss-auto-line/tree/master) disabled previously or in the spell
    * [ ] EITHER is used, depending on the instruction:
        * [`DssExecLib.increaseIlkDebtCeiling(ilk, amount, global)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
        * [`DssExecLib.decreaseIlkDebtCeiling(ilk, amount, global)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
        * [`DssExecLib.setIlkDebtCeiling(ilk, amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
    * [ ] Global debt ceiling (`vat.Line`) is updated accordingly, UNLESS specifically instructed not to, via EITHER:
        * `global` set to `true` in `increaseIlkDebtCeiling`/`decreaseIlkDebtCeiling`
        * [`DssExecLib.setGlobalDebtCeiling(amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
        * [`DssExecLib.increaseGlobalDebtCeiling(amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
        * [`DssExecLib.decreaseGlobalDebtCeiling(amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
* IF additional dependencies are present in the spell (e.g. under `./src/dependencies/`), LIST each dependency:
  * `DEPENDENCY_NAME`, LINK_TO_THE_DEPENDENCY_REPO
    * [ ] The dependency contracts/libraries source code matches corresponding audited GitHub source code
      * [ ] IF source code was audited, LIST audit links on the auditor's website
        * AUDITOR, AUDIT_URL
      * [ ] IF source code was not audited, obtain the permalink to the relevant repository from a trusted party (e.g. Gov Facilitators)
* IF onboarding is present
  * [ ] Insert and follow the relevant checklists below:
    * [Collateral Onboarding](./collateral-onboarding-checklist.md)
    * [RWA Onboarding](./rwa-checklists.md#rwa-onboarding-checklist)
    * [Teleport Onboarding](./teleport-onboarding-checklist.md)
* IF PSM migration, onboarding or offboarding is present:
  * [ ] Insert and follow the relevant checklists below:
    * [PSM Checklists](./psm-checklists.md)
* [ ] IF D3M onboarding is present, insert and follow [D3M Checklist](./d3m-checklist.md)
* IF crypto collateral offboarding is present in the spell
  * 1st stage collateral offboarding
    * [ ] Collateral type (`ilk`) is removed from AutoLine (`MCD_IAM_AUTO_LINE`) IF currently enabled
    * [ ] Collateral debt ceiling (`vat.ilk.line`) is set to `0`
    * [ ] Global debt ceiling (`vat.Line`) decreased by the total amount of offboarded ilks
  * 2nd stage collateral offboarding
    * [ ] All actions from the 1st stage offboarding are previously taken (EITHER in the current or past spells – check the archive)
    * [ ] Collateral liquidation penalty (`chop`) is set to `0` IF requested by governance
    * [ ] Flat keeper incentive (`tip`) is set to `0` IF requested by governance
    * [ ] Relative keeper incentive (`chip`) is set to `0` IF requested by governance
    * [ ] IF `chop` is set to `0`, both `tip` and `chip` must be `0`
    * [ ] IF `dust` is set to `0`, `tip` must be `0`
    * [ ] Max liquidation amount (`hole`) is adjusted via [`DssExecLib.setIlkMaxLiquidationAmount(ilk, amount)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol) IF requested by governance
    * [ ] Relevant clipper contract (`MCD_CLIP_`) is active (i.e. [`stopped`](https://github.com/sky-ecosystem/dss/blob/fa4f6630afb0624d04a003e920b0d71a00331d98/src/clip.sol#L97) is `0`)
    * [ ] Liquidations are triggered via (depending on governance instruction):
      * EITHER liquidation ratio (`spotter.ilk.mat`) being set very high in the spell (using `DssExecLib.setValue(DssExecLib.spotter(), ilk, "mat", ratio)`)
      * OR via enabling linear interpolation ([`DssExecLib.linearInterpolation(name, target, ilk, what, startTime, start, end, duration)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol))
        * [ ] Ensure `name` format matches "XXX-X Offboarding"
        * [ ] Ensure `target` matches `DssExecLib.spotter()` address
        * [ ] Ensure `ilk` format matches collateral type (`ilk`) name (`"XXX-X"`)
        * [ ] Ensure `what` matches string `"mat"`
        * [ ] Ensure `startTime` matches `block.timestamp`
        * [ ] Ensure `start` uses variable `CURRENT_XXX_A_MAT`
        * [ ] Ensure `start` matches current `spotter.ilk.mat` value
        * [ ] Ensure `end` uses variable `TARGET_XXX_A_MAT`
        * [ ] Ensure `end` value matches the instruction
        * [ ] Ensure `end` allows liquidation of all remaining vaults (`end` is bigger than `collateral_type_collateralization_ratio * risk_multiplier_factor`)
        * [ ] Ensure `duration` matches the instruction
    * [ ] Spotter price is updated via [`DssExecLib.updateCollateralPrice(ilk)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol) IF collateral have no running oracle (i.e. relevant `PIP_` contract have outdated `zzz` value)
    * [ ] Spotter price is updated after all other actions
    * [ ] Offboarding is tested at least via [`_checkIlkClipper` helper](https://github.com/sky-ecosystem/spells-mainnet/blob/7400e91c4f211fc24bd4d3a95a86416afc4df9d1/src/DssSpell.t.base.sol#L856)
* IF RWA updates are present
  * [ ] Insert and follow the relevant checklists below:
    * [RWA Update](./rwa-checklists.md#rwa-update-checklist)
* IF RWA offboardings are present
  * [ ] Insert and follow the relevant checklists below:
    * [RWA Offboarding](./rwa-checklists.md#rwa-offboarding-checklist)
* IF payments are present in the spell
  * IF `SKY` transfers are present
    * [ ] Recipient address in the instruction is in the checksummed format
    * [ ] Recipient address matches Exec Sheet
    * [ ] Recipient address variable name matches one found in `addresses_wallets.sol`
    * [ ] Transfer amount matches Exec Sheet
    * [ ] The transfers are tested via `testPayments` test
    * [ ] Sum of all SKY transfers tested in `testPayments` matches number in the Exec Sheet
  * IF `DAI` surplus buffer transfers are present
    * [ ] Each transfer is executed via [`DssExecLib.sendPaymentFromSurplusBuffer(JOIN, RECIPIENT, AMOUNT)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol), with `JOIN` being `DssExecLib.daiJoin()` and `AMOUNT` in whole token units
    * [ ] Recipient address in the instruction is in the checksummed format
    * [ ] Recipient address matches Exec Sheet
    * [ ] Recipient address variable name matches one found in `addresses_wallets.sol`
    * [ ] Transfer amount matches Exec Sheet
    * [ ] The transfers are tested via `testPayments` test
    * [ ] Sum of all DAI transfers tested in `testPayments` matches number in the Exec Sheet
  * IF `USDS` surplus buffer transfers are present
    * [ ] Each transfer is executed via [`DssExecLib.sendPaymentFromSurplusBuffer(JOIN, RECIPIENT, AMOUNT)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol), with `JOIN` being `DssExecLib.usdsJoin()` and `AMOUNT` in whole token units
    * [ ] Recipient address in the instruction is in the checksummed format
    * [ ] Recipient address matches Exec Sheet
    * [ ] Recipient address variable name matches one found in `addresses_wallets.sol`
    * [ ] Transfer amount matches Exec Sheet
    * [ ] The transfers are tested via `testPayments` test
    * [ ] Sum of all USDS transfers tested in `testPayments` matches number in the Exec Sheet
  * IF `SUBPROXY_METHODS` transfers are present
    * [ ] Each transfer is executed via `SubProxyLike(XXX_SUBPROXY).exec(SUBPROXY_METHODS, abi.encodeWithSelector(SubProxyMethodsLike.transfer.selector, TOKEN, RECIPIENT, AMOUNT));`
    * [ ] `SUBPROXY_METHODS` is fetched from chainlog
    * [ ] `XXX_SUBPROXY` is fetched from chainlog
    * [ ] `XXX_SUBPROXY` matches the SubProxy named in the Exec Sheet
    * [ ] `AMOUNT` has `TOKEN.decimals()` precision
    * [ ] Token transferred matches Exec Sheet
    * [ ] Recipient address in the instruction is in the checksummed format
    * [ ] Recipient address matches Exec Sheet
    * [ ] Recipient address variable name matches one found in `addresses_wallets.sol`
    * [ ] Transfer amount matches Exec Sheet
    * [ ] Transfers from `XXX_SUBPROXY` are tested via pre-cast token balance checks and exact `XXX_SUBPROXY`/recipient balance deltas
  * IF `DAI` / `SKY` / `USDS` / `SPK` streams (`DssVest`) are created
    * [ ] `VestAbstract` interface is imported from `dss-interfaces/dss/VestAbstract.sol`
    * [ ] `restrict` is used for each stream, UNLESS otherwise explicitly stated in the Exec Sheet
    * [ ] `usr` (Vest recipient address) matches Exec Sheet
    * [ ] `usr` address in the instruction is in the checksummed format
    * [ ] `usr` address variable name match one found in `addresses_wallets.sol`
    * [ ] `tot` (Total stream amount) matches Exec Sheet
    * [ ] IF `ether` keyword is used, comment is present on the same line `// Note: ether is a keyword that represents 10**18, not the ETH token`
    * [ ] IF vest amount is expressed in 'per year' or similar in the Exec Sheet, account for leap days
    * [ ] `bgn` (Vest start timestamp) matches Exec Sheet
    * [ ] `tau` is expressed as EITHER:
        * `fin - bgn` (i.e. `MONTH_DD_YYYY - MONTH_DD_YYYY`)
            * [ ] `fin` (Vest end timestamp) matches Exec Sheet
        * time interval (e.g. `365 days`)
    * [ ] `eta` (Vest cliff duration) matches the following logic
      * IF `eta` is explicitly specified in the Exec Sheet, then the values match
      * IF `eta` and `clf` (Cliff end timestamp) are not specified in the Exec Sheet, then `eta` is `0`
      * IF `clf` is specified, but `clf <= bgn`, then `eta` is `0`
      * IF `clf` is specified and `clf > bgn`, `eta` is expressed as `clf - bgn` (i.e. `MONTH_DD_YYYY - MONTH_DD_YYYY`)
    * [ ] IF `mgr` (Vest manager address) is specified in the Exec Sheet, matches the value, OTHERWISE matches `address(0)`
    * [ ] Ensure that max vesting rate (`cap`) is enough for the new streams
      * The maximum vesting rate (`tot` divided by `tau`) `<=` the maximum vest streaming rate (`cap`)
      * The maximum vesting rate (`tot` divided by `tau`) `>`  the maximum vest streaming rate (`cap`)
      * Calculate new `cap` value equal to 10% greater than the new maximum vesting rate, then round new `cap` up with 2 significant figure precision (i.e. 2446 becomes 2500)
    * IF max vesting rate (`cap`) is changed in the spell
      * [ ] Governance facilitators were notified
      * [ ] Exec Sheet contains explicit instruction
      * [ ] Exec Doc contains explicit instruction
    * IF new SKY streams ([DssVestTransferrable](https://github.com/sky-ecosystem/dss-vest/blob/master/src/DssVest.sol#L463)) are present
      * [ ] Vest contract's SKY allowance increased by the cumulative `total` (the sum of all `tot` values)
      * [ ] Ensure allowance increase follows archive patterns
    * IF new SPK streams ([DssVestTransferrable](https://github.com/sky-ecosystem/dss-vest/blob/master/src/DssVest.sol#L463)) are present
      * [ ] Vest contract's SPK allowance increased by the cumulative `total` (the sum of all `tot` values)
      * [ ] Ensure allowance increase follows archive patterns
    * [ ] Tested via:
      * `testVestDai`
      * `testVestSky`
      * `testVestSkyMint`
      * `testVestUsds`
      * `testVestSpk`
  * IF `DAI` / `SKY` / `USDS` / `SPK` vest termination (`Yank`) is present
    * [ ] Yanked stream ID matches Exec Sheet
    * [ ] `MCD_VEST_SKY_TREASURY` chainlog address is used for SKY stream `yank`
    * [ ] `MCD_VEST_SPK_TREASURY` chainlog address is used for SPK stream `yank`
    * [ ] `MCD_VEST_DAI` chainlog address is used for DAI stream `yank`
    * [ ] `MCD_VEST_USDS` chainlog address is used for USDS stream `yank`
    * [ ] Tested via:
      * `testVestDai`
      * `testVestSky`
      * `testVestSkyMint`
      * `testVestUsds`
      * `testVestSpk`
  * IF `SKY` / `SPK` vest rewards distribution is present
    * [ ] Rewards distribution contract address matches Exec Sheet
    * [ ] To prevent front-running DoS, the `distribute()` call is placed inside `if` block that checks whether the vesting stream’s unpaid amount is greater than 0
    * [ ] Tested via `testVestedRewardsDist`
* IF Prime Agent spells are present in the spell, LIST each Prime Agent spell:
  * `PRIME_AGENT_NAME`
    * [ ] Handover message is shared in the existing spell thread in the `#govops` Slack channel
    * [ ] Handover message includes the spell address, the spell hash and `direct execution: yes / no`
    * [ ] IF `direct execution` is `no`
      * [ ] The Prime Agent spell is plotted using [`DssExecLib.plotStarSpell(XXX_STARGUARD, XXX_SPELL, XXX_SPELL_HASH)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
      * [ ] `XXX` in `XXX_STARGUARD` matches the name of the Prime Agent
      * [ ] `XXX_STARGUARD` is fetched from chainlog
      * [ ] The test ensures the `XXX_SPELL` Prime Agent spell is executable via `StarGuardLike(XXX_STARGUARD).exec()` before `XXX_STARGUARD.maxDelay`
      * [ ] IF a plotted but not yet executed spell is still present in `XXX_STARGUARD`, Governance Facilitators are aware or have been notified
    * [ ] IF `direct execution` is `yes`
      * [ ] Provided mandatory explanation of why direct execution is required makes sense on the technical level
      * [ ] The hash is checked via `require(XXX_SPELL.codehash == XXX_SPELL_HASH, "XXX_SPELL/wrong-codehash");` inside the Core spell
      * [ ] The Prime Agent spell is executed via [`DssExecLib.executeStarSpell(XXX_PROXY, XXX_SPELL)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
      * [ ] `directExecutionEnabled` is `true` for `XXX_SPELL` in `testPrimeAgentSpellExecutions`
      * [ ] `XXX` in `XXX_PROXY` matches the name of the Prime Agent
      * [ ] `XXX_PROXY` is fetched from chainlog
    * [ ] Prime Agent spell address (`XXX_SPELL`) matches Exec Sheet
    * [ ] Prime Agent spell hash (`XXX_SPELL_HASH`) matches Exec Sheet
* IF a plotted Prime Agent spell is cancelled
  * [ ] The instruction names the Prime Agent spell to cancel and the Exec Sheet confirms it
  * [ ] `XXX` in `XXX_STARGUARD` matches the name of the Prime Agent
  * [ ] `XXX_STARGUARD` is fetched from chainlog
  * [ ] At the fork block, `spellData` on `XXX_STARGUARD` holds the spell to cancel
  * [ ] The cancellation is executed via [`DssExecLib.dropStarSpell(XXX_STARGUARD)`](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol)
  * [ ] A test asserts `spellData.addr == address(0)` and `prob() == false` on `XXX_STARGUARD` after the cast
* IF external contracts calls are present (Not Prime Agents, e.g. Starknet)
  * [ ] Target Contract doesn't block spell execution
  * [ ] External call is NOT `delegatecall`
  * [ ] Target Contract doesn't have permissions on the Vat
  * [ ] Target Contract doesn't do anything untoward (e.g. interacting with unsafe contracts)
  * [ ] Contracts deployed via `CREATE2` (e.g. if it looks like a vanity address) do not have `selfdestruct` in their code
  * [ ] MCD Pause Proxy doesn't give any approvals
  * [ ] All possible actions of the Target Contract are documented
  * [ ] Target contract is not upgradable
  * [ ] Target Contract is included in the ChainLog
  * [ ] Test Coverage is comprehensive
* IF SafeHarbor Agreement updates are present
  * [ ] Verify the spell matches the generated snippet, except for formatting, including every calldata entry and its order
  * [ ] Ensure the Agreement address is fetched from the `SAFE_HARBOR_AGREEMENT` Chainlog entry
  * [ ] Ensure the helper follows the established archive pattern, executing calls in order and reverting on any failed call
  * [ ] Confirm `testSafeHarborUpdateSelectors` passes rather than being skipped
* IF spell interacts with ChainLog
  * [ ] ChainLog version is incremented based on update type
    * Major -> New Vat (++.0.0)
    * Minor -> Core Module (DSS) Update (e.g. Flapper) (0.++.0)
    * Patch -> Collateral addition or addition/modification (0.0.++)
  * [ ] New addresses are added to the `addresses_mainnet.sol`
  * [ ] Changes are tested via `testChainlogIntegrity`, `testChainlogValues`, `testAddedChainlogKeys` and `testRemovedChainlogKeys`
* [ ] Ensure every spell variable is declared as `public`/`internal`
* [ ] Ensure `immutable` visibility is only used when fetching addresses from the `ChainLog` via `DssExecLib.getChangelogAddress(key)` and `constant` is used instead for static addresses
  * [ ] Fetch addresses as type `address` and wrap with `Like` suffix interfaces inline (when making calls), UNLESS archive patterns permit otherwise (such as `SKY`)
  * [ ] Use the [DssExecLib Core Address Helpers](https://github.com/sky-ecosystem/dss-exec-lib/blob/v0.1.0/src/DssExecLib.sol) where possible (e.g. `DssExecLib.vat()`)
  * [ ] `govGuard`, `setGlobalStabilityFee`, `setSurplusBuffer`, `setSurplusAuctionAmount` and `tryExecuteStarSpell` are NOT used (helpers retained in `DssExecLib` v0.1.0 with a usage restriction)
  * [ ] `DssExecLib.sky()` is used to fetch the governance token; `DssExecLib.mkr()` is NOT used for it, as it resolves the `MKR` ChainLog key (the legacy MKR token)
  * [ ] Where addresses are fetched from the ChainLog, the variable name must match the value of the ChainLog key for that address (e.g. `MCD_VAT` rather than `vat`)
* IF `TODO` comments are added to the spell or tests (other than the Exec Doc URL / Exec Hash placeholders)
  * [ ] Each `TODO` states the prerequisite for its removal (e.g. `// TODO: remove once <X> is enabled`)
  * [ ] Each `TODO` describes or references the relevant context
* Tests
  * [ ] Ensure that the `DssExecLib` address inside `foundry.toml` is not being modified by the spell PR
  * [ ] Check all CI tests are passing as at the latest commit
    _Insert most recent commit hash where CI was passing_
  * [ ] Ensure every test function is declared as `public`
    * [ ] IF the test needs to run, it MUST NOT have the `skipped` modifier; OTHERWISE, it MUST have the `skipped` modifier
  * [ ] Ensure each spell action has sufficient test coverage
    _List actions for which coverage was checked here_
  * [ ] Ensure that any other env variable does not affect execution of the tests (for example, by inspecting the output of `printenv | grep "FOUNDRY_\|DAPP_"`)
  * IF a new module is initialized via the spell, the tests must include
    * [ ] Sanity checks of the constructor arguments
    * [ ] Sanity checks of all values added/updated by the spell function
    * [ ] End-to-end "happy path" interaction with the module
  * [ ] Check all tests are passing locally using `make test`
    * [ ] Ensure every test listed in the _coverage_ item above is present in the logs and with the `[PASS]` prefix.

```
_Insert your local test logs here_
```

## Pre-Deployment Stage

* [ ] Wait till the Exec Doc is merged
* Exec Doc checks
  * [ ] Exec Doc for the specified date is found in the [`sky-ecosystem/executive-votes` GitHub repo](https://github.com/sky-ecosystem/executive-votes)
  * [ ] Exec Doc is located in the directory matching the target spell date year (`YYYY/`)
  * [ ] Exec Doc file name follows the format `executive-vote-YYYY-MM-DD-optional-description.md`
  * [ ] Extract _permanent_ URL to the raw markdown file and paste it below
    _Insert your Raw Exec Doc URL here_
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
  * [ ] Generate Exec Doc Hash via `make exec-hash date=YYYY-MM-DD`, replacing `YYYY-MM-DD` with the spell's `TARGET_DATE`
    _Insert your Exec Doc Hash here_
  * [ ] Using Exec Doc URL from the above, generate Exec Doc Hash via `cast keccak -- "$(curl '$URL' -o - 2>/dev/null)"`
    _Insert your Exec Doc Hash here_
  * [ ] Make sure that hash above doesn't match `keccak` hash of the empty string (`0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470`)
  * [ ] Using Exec Doc URL from the above, read spell instructions from the Exec Doc and list them below
    _List all instructions announced in the Exec Doc_
  * [ ] Office hours value in the Exec Doc matches the spell; IF the value is omitted from the Exec Doc, treat it as `false`
  * [ ] Sum of all payments in the Exec Doc matches the tests
  * [ ] Exec Doc URL in the spell comment matches your Raw Exec Doc URL above
  * [ ] Exec Doc URL in the spell comment refers to the [https://github.com/sky-ecosystem/executive-votes](https://github.com/sky-ecosystem/executive-votes) repository
  * [ ] Every action present in the spell code is present in the Exec Doc
  * [ ] Every action in the Exec Doc is present in the spell code
* Octane Review
  * [ ] Find the most recent "Sky Ecosystem: Spells mainnet" Octane analysis from [projects page](https://app.octane.security/projects) OR check report from [project link](https://app.octane.security/projects/p/fa7414c7-d44a-4a2d-b767-2ed7462547a5/)
  * [ ] On the spell PR branch, find the latest commit that changes a file in the analysis scope (`src/DssSpell.sol` or `src/dependencies`)
    ```
    git log -1 --format=%H -- src/DssSpell.sol src/dependencies
    ```
    ```
    Latest in-scope commit: _Insert commit hash_
    ```
  * [ ] IF no "Sky Ecosystem: Spells mainnet" Octane analysis exists on the latest in-scope commit or a later commit in the spell PR, notify the spell crafter
    * [ ] Wait until the Octane analysis is triggered by the crafter
  * [ ] Wait until the crafter finishes reviewing the analyses and shares every analysis they reviewed for this spell PR
    ```
    LIST shared analyses (analysis number - commit hash):
    _Insert analysis number_ - _Insert commit hash_
    ```
  * [ ] Ensure every Octane analysis for this spell PR that has an acknowledged finding (see the [project link](https://app.octane.security/projects/p/fa7414c7-d44a-4a2d-b767-2ed7462547a5/)) is included in the crafter's shared list, OTHERWISE notify the crafter
  * [ ] Ensure the most recent shared analysis ran against the latest in-scope commit or a later commit in the spell PR, OTHERWISE notify the crafter
  * [ ] Thoroughly inspect the project settings for signs of manipulation
    * [ ] Project type, target, and languages are correctly set as "Smart Contracts" and "Solidity"
    * [ ] Project name is correctly set
    * [ ] Dependency installation is enabled
  * [ ] Ensure every contract listed in on-chain dependencies has its source and ABI fetched from the correct chain
    * [ ] IF any contract has an unverified source, investigate the address (e.g. the source cannot be verified as the address is an EOA)
    * [ ] IF any contract has its source skipped or its selected chain does not match the chain it is deployed on, notify the spell crafter
  * For each shared analysis
    * [ ] Thoroughly inspect the analysis settings for signs of manipulation
      * [ ] Repository name and PR number are correctly set
      * [ ] Branch name is set to "master"
    * [ ] Thoroughly inspect the analysis scope for signs of manipulation
      * [ ] Scope of the analysis is set to `Targeted review` and only includes:
        * [ ] `src/DssSpell.sol`
        * [ ] IF `src/dependencies` is present, every file under the directory
        * [ ] No other files are included
    * [ ] Ensure no filters are applied to the analysis results
    * [ ] Ensure every finding is resolved or acknowledged with the crafter's reasoning, OTHERWISE notify the crafter
      * [ ] Ensure the crafter's reasoning explains why the finding does or does not matter, OTHERWISE raise it to the current spell group
  * [ ] IF any malicious or unexpected setting is found, including any configuration not listed above, raise it to the current spell group
* SafeHarbor pre-deployment check
  * [ ] Run `make safeharbor-test-spell` with `ETH_RPC_URL` set to Ethereum mainnet, even if the spell contains no SafeHarbor updates
    * [ ] The command passes with no SafeHarbor updates or validation warnings
    * [ ] The command exit code is `0`
    * [ ] The reported commit matches the latest reviewed spell commit
    * [ ] Paste the full command output below
      ```
      _Insert the full `make safeharbor-test-spell` output here_
      ```
    * [ ] IF validation warnings are reported, stop the review process and notify Governance Facilitators
* [ ] The commit reviewed in this checklist matches the latest commit in the spell PR
  _Insert latest reviewed commit hash_
* IF new commits are present after the previous review
  * [ ] Copy relevant checklist items from the above and redo them
  * [ ] Ensure newly added code is covered by tests
  * [ ] Check if chainlog needs to be updated
  * [ ] Copy over and redo "Tests" section from the above
  * [ ] IF a PR update changes the spell source, its dependencies, or its build configuration, redo affected items from the "Octane Review" section above
* Independently verify the CI-pinned Foundry release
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
* [ ] Do a final review of the checklist comment before posting to ensure all checks are correct and complete
* [ ] Verify that all checkboxes and strikethroughs display correctly in the rendered checklist comment before posting
* [ ] IF all checks pass, make sure to include explicit "Good to deploy" comment

## Deployed Stage

* Crafter's comment in the PR
  * [ ] Contains the exact Foundry verification command run before deployment
  * [ ] The command's `release=vMAJOR.MINOR.PATCH` argument matches `FOUNDRY_RELEASE` in CI
  * [ ] The command's `ignore-age=0/1` argument matches `FOUNDRY_IGNORE_AGE` in CI
  * [ ] Contains the complete verifier output
  * [ ] Shows that the verifier exited `0`
  * [ ] Shows that the desired and installed releases match the release pinned in CI
  * [ ] Contains a URL to the deployed spell
    * [ ] URL matches the spell address declared in `config.sol`
  * [ ] Contains a URL to the Tenderly Testnet
* Source code settings
  * [ ] Deployed spell is verified on etherscan
  * [ ] Optimization enabled: `false` UNLESS the contract size is too big AND all mitigation strategies (i.e.: removing revert strings) have failed
  * [ ] Default evmVersion
  * [ ] GNU AGPLv3 license
* Source code validity
  * [ ] Deployed spell code matches source on github. (can be checked via `make diff-deployed-spell` or manually)
  * [ ] No new changes are made after the previously given "good to deploy" comments from both official reviewers, EXCEPT for archival and deployed-spell values in config
* Deployed spell Etherscan checks
  * [ ] Ensure local code is up-to-date with the remote branch (e.g. `git pull`)
  * Automated checks via `make check-deployed-spell`
    * [ ] Verified
    * [ ] Valid license
    * [ ] Version matches
    * [ ] Optimizations are disabled
    * [ ] dss-exec-lib library address used (under 'Libraries Used') matches the hardcoded local `DssExecLib` address inside `foundry.toml`
    * [ ] `deployed_spell_created` matches deployment timestamp
    * [ ] `deployed_spell_block` matches deployment block number
  * Manual checks
    * [ ] Ensure `make deploy-info tx=<tx>` matches [config](https://github.com/sky-ecosystem/spells-mainnet/blob/master/src/test/config.sol)
      * [ ] `deployed_spell_created` timestamp
      * [ ] `deployed_spell_block` block number
    * [ ] Check again that the PR did not modify the `DssExecLib` address inside `foundry.toml`
    * [ ] Ensure Etherscan `Libraries Used` matches DssExecLib [Latest Release](https://github.com/sky-ecosystem/dss-exec-lib/releases/latest)
    * [ ] (For your tests to be accurate) git submodule hash matches [dss-exec-lib](https://github.com/sky-ecosystem/dss-exec-lib/releases/latest) latest release's tag commit and inspect diffs if doesn't match to ensure expected behaviour
* Tenderly Testnet checks
  * [ ] A testnet with the name matching spell description is found at [maker dashboard](https://dashboard.tenderly.co/maker/virtual-networks)
  * [ ] The testnet name is unique (previous testnets does not have the same name)
  * [ ] Cast transaction is set to the correct "receiver" (matches deployed spell address)
  * [ ] All actions are executed in the transaction trace
  * [ ] No reverts are present that block execution
  * [ ] No out-of-gas errors are present
  * [ ] Independently run `make safeharbor-verify` with `ETH_RPC_URL` set to the Testnet RPC, even if the spell contains no SafeHarbor updates
    * [ ] The Agreement matches the approved Sheet with no updates or validation warnings
    * [ ] IF validation warnings are reported, stop the review process and notify Governance Facilitators
* Archive checks
  * [ ] IF this is a regular spell, run `make diff-archive-spell` for the current date or `make diff-archive-spell date="YYYY-MM-DD"` for a specific date
  * [ ] OTHERWISE, for an out-of-schedule spell, run `make diff-archive-spell date="YYYY-MM-DD-oos"`
  * [ ] Ensure the date matches the Target Date in the Exec Doc
* Tests
  * [ ] Ensure that the `DssExecLib` address inside `foundry.toml` is not being modified by the spell PR
  * [ ] Check all CI tests are passing as at the latest commit
    _Insert most recent commit hash where CI was passing_
  * [ ] Ensure that any other env variable does not affect execution of the tests (for example, by inspecting the output of `printenv | grep "FOUNDRY_\|DAPP_"`)
  * [ ] Check all tests are passing locally using `make test`
* [ ] Publish an explicit "good to handover" comment confirming the crafter's deployment information

```
_Insert your local test logs here_
```

## Handover and Merge Stage

* [ ] Check that the spell address posted by the crafter in the [Sky Core Executive Vote Address Handover Thread](https://forum.skyeco.com/t/sky-core-executive-vote-address-handover-thread/27995) is correct
* [ ] Confirm the address in the thread – via the forum "Reply" button on the post containing the current spell address, restating the address to make later edits detectable
  * Example: ``Confirming {YYYY-MM-DD} Core Spell at [`{SPELL_ADDRESS}`]({BLOCK_EXPLORER_URL}).``
  * [ ] Wait until both spell reviewers confirm the spell address in the Handover Thread
  * [ ] Wait until Responsible Governance Facilitator confirms handover in the Handover Thread
* [ ] Ensure that no changes were made to the code since the spell was deployed and archived
* [ ] Approve spell PR for merge via 'Approve' review option
