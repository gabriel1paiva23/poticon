# Poticon (POT)

Poticon é uma criptomoeda experimental criada a partir do Bitcoin Core v29.0
(licença MIT), com prova de trabalho SHA-256d.

> **Aviso:** projeto experimental, sem valor de mercado e sem garantias.
> Não guarde nada que você não possa perder. Redes novas com pouco poder de
> mineração são vulneráveis a ataques de 51%. Não existe venda nem pré-venda de POT.

## Carteira web

Carteira que roda no navegador (as chaves ficam só no seu aparelho):
https://gabriel1paiva23.github.io/poticon-wallet/

Ela gera 12 palavras de backup, cria endereços que começam com "P", mostra o
saldo, recebe e envia POT, assinando as transações no próprio navegador. Para
consultar saldo e enviar, ela precisa de um servidor ligado a um nó do Poticon.

## Parâmetros

| Parâmetro | Valor |
|---|---|
| Ticker | POT |
| Algoritmo | SHA-256d |
| Tempo entre blocos | 2,5 minutos |
| Recompensa inicial | 50 POT |
| Maturação da recompensa | 100 blocos |
| Halving | a cada 1.000.000 blocos (cerca de 4,75 anos) |
| Emissão total prevista | cerca de 100 milhões de POT |
| Ajuste de dificuldade | a cada 2016 blocos |
| Dificuldade inicial | `0x1d0ffff0` |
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

Os programas ficam em `build/bin`: `poticond` (nó) e `poticon-cli` (comandos).

## Rodar um nó

```bash
./build/bin/poticond -daemon
./build/bin/poticon-cli getblockchaininfo
```

Os dados ficam em `~/.poticon`. Para se conectar a outro nó:

```bash
./build/bin/poticon-cli addnode IP:29333 add
```

## Minerar

O nó não tem minerador embutido. Para gerar blocos para um endereço seu:

```bash
./build/bin/poticon-cli createwallet minha
ADDR=$(./build/bin/poticon-cli -rpcwallet=minha getnewaddress "" legacy)
./build/bin/poticon-cli -rpcwallet=minha generatetoaddress 1 $ADDR 2000000000
```

Na dificuldade inicial, um núcleo de processador leva em média cerca de 7 minutos por bloco.

## Transparência

- Os blocos minerados até a divulgação pública foram minerados pelo criador do projeto.
- Este repositório é um fork de [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin).
  O crédito pelo código base é dos colaboradores do Bitcoin Core.

## Licença

MIT, a mesma do Bitcoin Core (veja o arquivo `COPYING`).
