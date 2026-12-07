# Poticon (POT)

Poticon é uma criptomoeda experimental criada a partir do Bitcoin Core v29.0
(licença MIT). Usa prova de trabalho SHA-256d.

> **Aviso:** projeto experimental e sem valor de mercado. Não guarde nada
> que você não possa perder. Redes novas com pouco poder de mineração são
> vulneráveis a ataques de 51%.

## Parâmetros

| Parâmetro | Valor |
|---|---|
| Ticker | POT |
| Algoritmo | SHA-256d |
| Tempo entre blocos | 2,5 minutos |
| Recompensa inicial | 50 POT |
| Halving | a cada 1.000.000 blocos (cerca de 4,75 anos) |
| Oferta máxima | cerca de 100 milhões de POT |
| Ajuste de dificuldade | a cada 2016 blocos |
| Porta P2P / RPC | 29333 / 29332 |
| Endereços | começam com "P" |
| Bech32 | `pot` |
| Bloco gênese | `0000000a695de38e09455455a9c6615bfc4c1b5fa1eb3de23358265c03d42ccd` |

A recompensa do bloco gênese não é gastável (regra herdada do Bitcoin Core).

## Compilar (Ubuntu / WSL)

```bash
sudo apt install -y build-essential cmake pkgconf python3 libevent-dev libboost-dev libsqlite3-dev git
git clone https://github.com/gabriel1paiva23/poticon.git
cd poticon
git checkout poticon-main
cmake -B build -DBUILD_GUI=OFF -DBUILD_TESTS=OFF -DBUILD_BENCH=OFF
cmake --build build -j2
```

## Rodar

```bash
./build/bin/poticond -daemon
./build/bin/poticon-cli getblockchaininfo
```

Dados em `~/.poticon`. Para se conectar a outro nó:

```bash
./build/bin/poticon-cli addnode IP:29333 add
```

## Transparência

- O bloco 1 foi minerado pelo criador do projeto (50 POT). Não há pré-mineração além disso.
- Este repositório é um fork de [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin).
  Todo o crédito do código base é dos colaboradores do Bitcoin Core.

## Licença

MIT, a mesma do Bitcoin Core (veja o arquivo `COPYING`).
