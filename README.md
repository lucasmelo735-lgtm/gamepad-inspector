# UPStation Gamepad Inspector

Beta 0.1.0 — testador local no navegador.

## Publicação
Settings → Pages → Deploy from a branch → main → /(root) → Save.

## PS3
Instale [DsHidMini](https://github.com/nefarius/DsHidMini). Para teste básico, use XInput. Para pressão, tente SDF com Digital + Analogue, deadzones desativadas e Chrome/Edge desktop. WebHID experimental; depende da exposição dos relatórios pelo driver. Bluetooth requer configuração compatível com BthPS3.

Referências: [descritor SDF](https://github.com/nefarius/DsHidMini/blob/master/driver/HID/01_SDF_Col1_GamePad.h), [conversão](https://github.com/nefarius/DsHidMini/blob/master/driver/DsHid.c).

## Validação
Testes sintéticos iniciais do decodificador e cálculo radial passaram. Testes físicos, pressão gradual, reconexão e vibração pendentes. Sensores, bateria, gatilhos adaptativos e vibração individual ainda não implementados. Métricas representam dados do navegador, não medições elétricas.
