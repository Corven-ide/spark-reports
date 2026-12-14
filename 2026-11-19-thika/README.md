# Thika community session, 19 Nov 2026

Corven session at the MKU Innovation Hub, Thika, run under the CKB Spark Program.
38 people attended. Discussion: [Spark Program thread](https://talk.nervos.org/t/spark-program-proposal-corven-cloud-native-ide/10807).

## Where the data comes from

Corven moved to a new server on 4 Dec 2026. The usage data in this folder was exported from the previous database before it was deleted. The per-action event log with a workshop label on each row only started on 4 Dec, so this session has no label. Its rows are taken by date (19 Nov, UTC).

- **Builds, tests, accounts and workspaces** rely on that export. They leave nothing on chain, so they can't be checked independently.
- **Testnet deploys** can be checked on chain. None happened on 19 Nov.

## Data

[`events.csv`](events.csv) has one row per action on 19 Nov 2026 (UTC).

| Column | Meaning |
|---|---|
| `time_utc` | Time, to the minute |
| `participant` | Anonymous label (P01–P25), numbered by first action |
| `workspace` | Anonymous label (W01–W26) |
| `kind` | `ACCOUNT_CREATED`, `WORKSPACE_CREATED`, `BUILD`, `TEST` (also possible, but none occurred: `DEPLOY_DEVNET`, `DEPLOY_TESTNET`) |
| `guest` | `t` if the person used Corven without signing in |
| `template` | Starting template |
| `exit_code` | For `BUILD` / `TEST`: `0` = success |

The file has no names, emails, wallet addresses or code.

## Results

| Step | Participants |
|---|---|
| Used Corven (accounts with any activity) | 25 (24 as guests) |
| Built a script | 22 |
| Built successfully | 22 |
| Ran tests | 12 |
| Tests passed | 9 |
| Deployed (devnet or testnet) | 0 |
| Fiber exercises | Not recorded: Fiber events have only been tracked since 7 Dec 2026 |

- 52 build runs: 40 succeeded, 12 failed. Everyone who built got a successful build in the end.
- All workspaces started from the `hello-world` template.
- Activity runs from 10:00 to 15:05 UTC (13:00–18:05 local time).

## Takeaways

- **Deploying is where newcomers stopped.** 22 built, but nobody deployed. The one-hour slot was too short to get there, and wallet connection in the installed app (raised at the session) also blocks it.
- **Testing was the second drop-off.** About half of those who built went on to run tests.
- **Build errors were common but recoverable.** 12 of 52 builds failed, and every builder recovered.
- **No surveys.** Feedback came from one-on-one conversations.

## Feedback and its status

Status as of 14 Dec 2026.

| Feedback | Status |
|---|---|
| Wallet connection fails when Corven is installed as an app (PWA or desktop), so users go back to the browser to sign and deploy | Being investigated. Separately, a JoyID sign-in rejection reported by the committee was fixed on 14 Dec 2026: the sign-in message no longer contains a code shaped like a transaction hash |
| An MCP server, to use Corven from VS Code and AI coding assistants | Shipped 7 Dec 2026: build, test, devnet deploy and Fiber tools for MCP clients ([plugin repo](https://github.com/Corven-ide/corven-claude-plugin)) |
| Mainnet deployment | Not started. The IDE deploys to devnet and testnet only. Planned with network selection, explicit confirmation and a fee preview |

## Changes for the next session

- A guided deploy step to a private devnet, which needs no wallet. Testnet deploy is optional, for people who already have a wallet.
- An exercise sheet that includes the test step, with the expected output, plus a short common-errors handout.
- A sign-up link per event (`?cohort=<event>`), so every action is counted for that event and not read off a date range.
- The pre- and post-session surveys from the proposal, published in anonymised form.
