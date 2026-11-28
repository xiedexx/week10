# Неделя 10 — CPI и вывод из vault

Сквозной проект курса Solana Builders: **Liquidity Vault** — программа на Anchor, которая принимает токены пользователей в общий «котёл» и выдаёт взамен share-токены (долю).

## В devnet

| | |
|---|---|
| Программа | [`12FLqpW7…`](https://explorer.solana.com/address/BcLsoNotWG4fGDxi9p2tPFYT7evB1FZVKjCWpTfyaBbQ?cluster=devnet) |
| Тестовый токен | [`Dc3SwyAQ…`](https://explorer.solana.com/address/3JreY3e3Q7sR5HUBXYZdM8HbtGTPei3J8voJoGAWAq7G?cluster=devnet) |
| VaultState | [`98aZwi8Y…`](https://explorer.solana.com/address/HgxvVDCRoV1xKxwr3x5NjxZgtxSighh7LQVHMjh4cCXw?cluster=devnet) |
| Хранилище токенов | [`AxCKqb7u…`](https://explorer.solana.com/address/Ee1g9bnhcWpcLuQCupv3PHmx8ny6U7iZSktfh6ZsNAcs?cluster=devnet) |
| Share-токен | [`CoAP8hLS…`](https://explorer.solana.com/address/3zEJCYNKxHAPzkxCfX9iRAkHh3W6EoE2Fjz78LYjyV3p?cluster=devnet) |
| Карточка пользователя | [`HuCyfSn3…`](https://explorer.solana.com/address/8ca8zAtvBTds7ibDA9o5m2vRmKf2heMS9pNi42Y6NA4H?cluster=devnet) |
| Транзакция `initialize_vault` | [tx](https://explorer.solana.com/tx/3dv7ntM4Bj27opRNCDULaar5PhDTuPkxUyPPAZZcbQxF3nwWw4pMoK3SKXePMTx6AakRiXfi9Di17J6UGWuzCSkw?cluster=devnet) |
| Транзакция `create_user_card` | [tx](https://explorer.solana.com/tx/2uKza1MhKaSgTCsABK1WB1L6ZR9MjtveqpfgEiAAKRePRbUekp97FTjZUjQffK28gHEjjdvWQxz1LUSaixez1Jti?cluster=devnet) |
| Транзакция `deposit(100)` | [tx](https://explorer.solana.com/tx/3NerLfEVWrzPn9LbT1qsVyqhmjpMwdJRapFPZCWrnydgcTZ2VtXJrkPJrfSUCqDghgu4HZab4vKA7wiLD9iwYqBg?cluster=devnet) |
| Транзакция `withdraw(40)` | [tx](https://explorer.solana.com/tx/5xfWr9imXc2fRHgA9baRv6mRNu36tdZUfxmvsoPapgEPNG9FrQ5DqsLNGrAfwvYfEdM4sJaqmgp4Gf1JbM8Q32yK?cluster=devnet) |

## Что сделано

`withdraw(shares)` — пользователь возвращает share-токены и забирает свою долю: `tokens = shares × total_tokens / total_shares`.

## Какие CPI видны в транзакции вывода

Открой [транзакцию withdraw](https://explorer.solana.com/tx/5xfWr9imXc2fRHgA9baRv6mRNu36tdZUfxmvsoPapgEPNG9FrQ5DqsLNGrAfwvYfEdM4sJaqmgp4Gf1JbM8Q32yK?cluster=devnet) → блок **Instructions** → внутри инструкции нашей программы два **inner instructions** в Token Program:

| # | Inner instruction | Кто подписывает | Зачем |
|---|---|---|---|
| 1 | `Burn` | пользователь (его подпись пробрасывается в CPI) | сжечь возвращённые shares |
| 2 | `TransferChecked` | **PDA `VaultState`** — `invoke_signed` с seeds `["vault", mint, bump]` | отправить токены из хранилища пользователю |

У PDA нет приватного ключа, поэтому подписать перевод из хранилища может только сама программа (в Anchor — `CpiContext::new_with_signer`). Человек такую транзакцию подделать не может.

В примере: внесено 100, выведено 40 shares → получено 40 токенов, в vault осталось `total_tokens = 60`, `total_shares = 60`.

Ошибки: `ZeroAmount`, `VaultEmpty`, `WithdrawTooSmall`; больше своих shares — падает `burn` в Token Program; без карточки — `AccountNotInitialized`.

## Схема аккаунтов

```
                 ┌──────────────────────────────┐
  admin ───────► │ VaultState  PDA ["vault", mint] │  admin, token_mint, total_tokens, total_shares
                 └──────┬───────────────┬──────────┘
          authority     │               │   mint authority
                        ▼               ▼
   vault_token_account PDA          share_mint PDA
   ["vault_tokens", mint]           ["share_mint", mint]
   (здесь лежат токены)             (квитанции-доли, 6 знаков)

  user ───────► UserCard PDA ["user_card", vault_state, user]   deposited, shares
```

| Аккаунт | Seeds | Владелец / authority | Что хранит |
|---|---|---|---|
| `VaultState` | `["vault", token_mint]` | программа | admin, токен, адреса хранилища и share-токена, `total_tokens`, `total_shares` |
| `vault_token_account` | `["vault_tokens", token_mint]` | PDA `VaultState` | внесённые токены |
| `share_mint` | `["share_mint", token_mint]` | PDA `VaultState` | share-токен (выпускает только программа) |
| `UserCard` | `["user_card", vault_state, user]` | программа | сколько пользователь внёс и сколько у него shares |

Хранилищем и share-токеном распоряжается PDA, у которого нет приватного ключа. Поэтому ни админ, ни кто-то другой не может забрать токены или напечатать shares в обход программы. Адрес карточки вычисляется из адреса пользователя, так что её всегда можно найти без списка всех пользователей.

## Запуск

```bash
npm install
anchor build
npm test                       # 13 тестов на локальном валидаторе
anchor deploy --provider.cluster devnet
ANCHOR_PROVIDER_URL=https://api.devnet.solana.com ANCHOR_WALLET=~/.config/solana/id.json npm run devnet
```

`npm run devnet` создаёт тестовый токен, проходит весь сценарий недели и печатает ссылки на Explorer.

Файлы ключей (`*-keypair.json`, `id.json`) в репозиторий не попадают: они в `.gitignore`.
