# cripsy-binary-api (Python)

Bindings nativos del núcleo Rust [`cripsy-binary-api`](https://crates.io/crates/cripsy-binary-api)
para IQ Option y Deriv. Wheel `abi3` para CPython 3.10 o superior.

```python
from cripsy_binary_api import Client

cliente = Client.connect_deriv()          # modo público, sin credenciales
print(len(cliente.assets()), "activos")
print(cliente.candles("R_100", interval=60, count=5)[-1]["close"])
cliente.close()
```

La documentación completa, límites y credenciales están en
[`docs/python/01_python.es.md`](https://github.com/ionixcorp/cripsy_binary_API/blob/master/docs/python/01_python.es.md).

Licencia MIT. Proyecto independiente: no afiliado a IQ Option ni a Deriv.


## IQ Option: comisión y payout en vivo

La sesión escucha en segundo plano los eventos `commission-changed`. La consulta
`latest_commission` solo lee la caché local y no bloquea el canal de órdenes:

```python
cliente = Client.connect_iqoption(email, password, practice=True)
estado = cliente.latest_commission(
    "BTCUSD-op",
    "turbo-option",
    max_age_ms=5000,
)
# estado["payout_percent"] = 100 - estado["commission_value"]
# Solo considerar el dato si estado["found"] y estado["fresh"] son True.
if not estado["found"] or not estado["fresh"]:
    raise RuntimeError("Payout no disponible o desactualizado; no enviar orden")
```

La caché puede estar vacía hasta que IQ Option publique el primer evento para
ese activo y tipo de instrumento. Un dato ausente o caducado no debe usarse
para enviar una orden.
