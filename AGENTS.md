# Repository Guidelines

## Project Structure & Module Organization
The `src/rtb_agent` package holds the reinforcement learning agent, evaluation entry points (e.g., `evaluate_episode.py`, `evaluate_improved.py`), and experiment configs in `config.cfg`. The custom OpenAI Gym environment is packaged under `src/gym-auction_emulator`, and must stay installable so `gym.make('AuctionEmulator-v0')` resolves. Checkpoints are written to `models/`, while raw iPinYou splits and engineered features live in `data/`. Ancillary references, figures, and tutorial material are placed under `img/`, `Tutorial.ipynb`, and the zipped paper assets.

## Build, Test, and Development Commands
Create an isolated environment and install dependencies with:
```bash
pip install -r requirements.txt
```
Train the DRLB policy using the provided helper, which wires configs and logging:
```bash
bash train_rl_bid.sh
```
During debugging it is common to run the agent directly:
```bash
python src/rtb_agent/rl_bid_agent.py
```
Evaluations for each benchmark budget can be reproduced via:
```bash
python src/rtb_agent/evaluate_episode.py
```
Adjust command arguments or config sections rather than editing constants inside scripts.

## Coding Style & Naming Conventions
Python files follow PEP 8 with 4-space indentation, descriptive snake_case function names (`calc_greedy`, `set_seed`), and short modules per concept (agent, model, reward_net). Keep tensors on the same device, seed randomness via `model.set_seed`, and document any new hyperparameters in the relevant `[experiment_type]` block within `config.cfg`. Reuse existing logging patterns that print summarized episode stats.

## Testing Guidelines
There is no standalone unit test suite, so rely on deterministic evaluation scripts. Save checkpoints to `models/` and verify log output for all canonical budgets (1/2 to 1/32 CPM) before submitting. When adding new experiments, create a matching `evaluate_*.py` script mirroring the file name of the trained model, and ensure it reads data from `data/ipinyou/<campaign>/`. Include sample stdout snippets in the PR to demonstrate click and spend deltas.

## Commit & Pull Request Guidelines
Recent history uses succinct, lowercase summaries (e.g., `rtb_agent: tune epsilon`). Follow the pattern `component: action` where possible, keep to <60 characters, and push logical batches only. For PRs, describe the motivation, list config or data prerequisites, link any related paper section, and attach evaluation evidence (tables or console snippets). Flag breaking config changes prominently and mention whether retraining or reprocessing data is required.

## Configuration & Data Notes
Always update both `src/gym-auction_emulator/gym_auction_emulator/envs/config.cfg` and `src/rtb_agent/config.cfg` when switching between training and evaluation to keep agent/environment expectations aligned. Reference data paths relative to repo root so scripts remain portable, and never commit proprietary datasets—provide download instructions or `.gitignore` entries instead.
