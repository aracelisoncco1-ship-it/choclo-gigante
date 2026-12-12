# 🕵️ Informe del detective: RACS

| | |
|---|---|
| **Detective** | RACS |
| **Placa** | 123 |
| **Cuenta pública** | [`GAY77SPVHKYIPOYCZFPKZAFFPUKTL2IUMTZJ7M7ULCGZ2HAKIRFLILRU`](https://stellar.expert/explorer/testnet/account/GAY77SPVHKYIPOYCZFPKZAFFPUKTL2IUMTZJ7M7ULCGZ2HAKIRFLILRU) |
| **Presupuesto** | 0.04 USDC |
| **Gasto total** | 0.0321 USDC |
| **Sospechoso acusado** | kapchi |
| **Resultado** | ✅ Caso resuelto en el intento 1 · puesto 5 del ranking |

## Compras (cada una es un pago x402 público en Stellar testnet)

| Compra | Precio | Pago en Stellar Expert |
|---|---|---|
| `GET /pista/1` | 0.001 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/1393f2b128e1a1fdb02d3c02b5708c91522cf15dddbba4939c0aab76402cbe9e) |
| `GET /pista/4` | 0.0011 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/a4ce21696e4fddf5e36e1b21ca5516509e8e3d938ce764119cabab49f9d22f3f) |
| `GET /pista/5` | 0.02 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/83a9819b3234332a1feec81353316fb4aca7880028d847c216ca1318daea03db) |
| `POST /acusar` → kapchi | 0.01 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/35e427c640816bc5c82393ef300bce71ce40ab47eaadf8425f84c9145e04ce2e) |

## Razonamiento

Paso 1 · comprar GET /pista/1: Obtener información sobre el candado del almacén para descartar acceso no autorizado.

Paso 2 · comprar GET /pista/4: Obtener pista sobre los granos junto a la caja vacía para descartar sospechosos

Paso 3 · comprar GET /pista/1: Iniciar con la pista más barata para conocer el candado del almacén

Paso 4 · comprar GET /pista/4: Obtener pista de los granos junto a la caja vacía para descartar sospechosos

Acusé a kapchi: Porque si se vio salir a alguien con manta de quesera y solo ella los guarda ahi

---
_Generado con `pnpm caso:cerrar`. Caso: El Caso del Choclo Gigante · Stellar AI Lab - Cusco · red: Stellar testnet._
