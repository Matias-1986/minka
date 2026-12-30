# Integración Stellar

Estado al 26 de diciembre de 2026: `MINCATOKEN` está emitido en Stellar Testnet y hay entregas confirmadas de inversiones del piloto. El servidor usa `@stellar/stellar-sdk`, abre la cuenta de la persona, crea la trustline y envía las unidades cuando el backoffice acredita el pago con dos aprobaciones. No hay contrato Soroban y Mainnet está bloqueado.

El asset es una demostración. No otorga un derecho real sobre ningún proyecto.

## Qué quedó en la red

| | |
|--|--|
| Red | Testnet |
| Código | `MINCATOKEN` |
| Emisor | `GA2YG2LK7NLZI32AGDDHBVUN52YYRFON5JJ2SHXRSVJZTXIEWRXWSACD` |
| Distribución | `GD6XIIHWMRSEOIGGAVY4GC5W3WUW54WIWJ5ECH3JJNEIXKADZUKSAF47` |
| Trustline | [`b2dccd126f7d2beac96af140c4b57371b5d9be78ff29637d5506d285c9424815`](https://stellar.expert/explorer/testnet/tx/b2dccd126f7d2beac96af140c4b57371b5d9be78ff29637d5506d285c9424815) |
| Emisión | [`91e4e35f087e85896d377551a816f17b11ac548309a96a36679d21fa3322d9ee`](https://stellar.expert/explorer/testnet/tx/91e4e35f087e85896d377551a816f17b11ac548309a96a36679d21fa3322d9ee) |
| Entrega de 30.000 | [`de9b607b6a75ece8ee086f63201650938160cc999961d27a472fff29dab98bea`](https://stellar.expert/explorer/testnet/tx/de9b607b6a75ece8ee086f63201650938160cc999961d27a472fff29dab98bea) |
| Entrega INV-20261221-68823 | [`6507b67c93da403b73ce3e8f999a199f04ee91f92b0163d21ce9e0ebbbcc6e15`](https://stellar.expert/explorer/testnet/tx/6507b67c93da403b73ce3e8f999a199f04ee91f92b0163d21ce9e0ebbbcc6e15) |

Horizon confirmó esas transacciones. El registro público de la oportunidad guarda cuentas y hashes, no secretos.

## Cómo se usa en el producto

1. La persona invierte y el pago queda pendiente.
2. Una persona del backoffice propone la acreditación.
3. Otra persona la aprueba.
4. El servidor entrega una unidad `MINCATOKEN` por cada dólar de capital.
5. La posición muestra el hash y el enlace a Stellar Expert.

SEP-53 se usa para probar control de una billetera. Guardar la dirección pública, sin esa firma, no alcanza.

## Qué no hace todavía

- No hay contrato Soroban.
- No opera en Mainnet.
- El hash prueba el movimiento en Testnet. No reemplaza la constancia de la posición ni otorga un derecho real.
