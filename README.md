# Landed

**A jackpot game on Solana where every cash-out arrives exactly once, even when the payout step fails.**

Landed uses MagicBlock, which runs a game on a fast side network and saves the result to Solana. It was built for the Solana Blitz v10 hackathon and uses test money only.

> **Where the code is.** The project is on the [`claude/landed-solana-hackathon-93mmyc`](https://github.com/Emediong-Etuk/Landed/tree/claude/landed-solana-hackathon-93mmyc) branch and hasn't been merged into `main` yet. That branch has the full technical README.

## The problem

On this setup, cashing out takes two steps: your game balance goes down, then the money is sent on Solana. If the second step fails, it can be dropped silently. The balance is gone, the money never arrives and no error appears.

## How Landed fixes it

```mermaid
flowchart LR
  A[You cash out] --> B[Withdrawal is recorded first]
  B --> C{Did the payout work?}
  C -- Yes --> D[Paid, with a receipt]
  C -- No --> E[Anyone can trigger the rescue]
  E --> D
```

- **Record before paying.** The withdrawal is written down before any money moves.
- **One receipt per withdrawal.** If the payout and a rescue race each other, only one can create the receipt.
- **Anyone can finish it.** A rescue always pays the original owner. The website does this by itself after 8 seconds.

## How it was built

**1. The shared rules.** The payout and winner calculations were written as a separate Rust library, then copied to TypeScript. Both are checked against the same test values.

**2. The settlement first.** Withdrawals and rescues were built and tested before the game. A simple version without the fix, `naive_cashout`, shows the money being lost.

**3. The game.** Random draws, refunds for rounds that can't finish and automatic round timers came next.

**4. A checker.** A separate tool rebuilds each round from the chain and confirms that the money adds up. It was tested with deliberately altered data.

**5. The website.** It shows the pot, tracks each payout and has a "Fault Lab" where you can break a payout and watch it recover.

**6. Devnet.** The programs were deployed to Solana's devnet at the end. Results that weren't measured there are marked as not measured.

## Run it yourself

You need Rust, Solana 3.1.9, Anchor 1.0.2, Node.js 22 and pnpm 10.

```bash
git clone -b claude/landed-solana-hackathon-93mmyc https://github.com/Emediong-Etuk/Landed.git
cd Landed
pnpm install
pnpm build:programs
pnpm test:all
```
