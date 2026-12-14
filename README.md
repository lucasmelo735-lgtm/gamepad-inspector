# UPStation Gamepad Inspector

Beta 0.7.0 — ferramentas de diagnóstico e calibração local no navegador.

- [Testador de controles](https://lucasmelo735-lgtm.github.io/gamepad-inspector/)
- [Calibração PlayStation](https://lucasmelo735-lgtm.github.io/gamepad-inspector/calibration-playstation.html)

## Diagnóstico

Teste livre via Gamepad API, desenhos interativos, drift, jitter, circularidade, vibração quando suportada e relatório JSON. Diagnóstico guiado independente de LX, LY, RX e RY, com limites configuráveis. Não exige registro anterior ao reparo. Um resultado inconclusivo pode decorrer de movimento insuficiente; não comprova dano físico.

## Calibração PlayStation — experimental

Use Chrome ou Edge desktop, HTTPS, USB e controles originais. Desative Bluetooth e feche outros calibradores. No DualSense Edge, mantenha ambos os módulos conectados. Não interrompa uma gravação.

| Modelo | Centro e amplitude | Ajuste fino | Gravação permanente |
|---|---|---|---|
| DualShock 4 V1/V2 | Sim | Não | Sim |
| DualSense | Sim | 16 bits | Sim |
| DualSense Edge | Sim | 12 bits | Sim, com intervenção física nos módulos |

Calibre temporariamente primeiro. Confira a resposta dos analógicos. A gravação permanente é opcional, separada e exige confirmação. No Edge, a gravação permanente exige a desativação física da proteção de escrita nos dois módulos: 1,8 V no TP adequado, conforme a revisão e a [documentação com fotos](https://github.com/lewy20041/Dualsense_Edge_Modules_Callibration). A foto original `wire.png` de lewy20041 (MIT) é exibida automaticamente na seção do Edge e pode ser ampliada. O software não detecta o jumper; exige confirmação manual de cada módulo antes de enviar a sequência de gravação. A calibração temporária não exige essa confirmação. Após confirmar, utiliza a sequência específica de desbloqueio lógico, gravação e restauração da proteção lógica. Se ocorrer erro, não repita automaticamente: desligue, reconecte e avalie o controle. Após salvar, desligue completamente e reconecte para verificar a persistência; uma resposta HID válida não comprova, por si só, persistência.

Ajuste fino: 12 palavras brutas de calibração, não porcentagens. A captura gráfica direta de bordas ainda está pendente. A calibração Xbox está em uma página separada.

Referência dos protocolos e ilustrações DS4/DS5: [DualShock Tools](https://github.com/dualshock-tools/dualshock-tools.github.io), licença MIT, copyright 2024 the_al; aviso integral nas páginas.

## Calibração Xbox — experimental
[Calibrador Xbox](https://lucasmelo735-lgtm.github.io/gamepad-inspector/calibration-xbox.html)

WebUSB/GIP via USB; Windows exige WinUSB no dispositivo correto (Zadig). Feche Xbox Accessories e outros aplicativos e restaure o driver original depois. Xbox Series (045E:0B12): procedimento de calibração original com seleção individual de analógico ou gatilho, consulta dos limites, movimento guiado e leitura do estado do firmware. O firmware apaga os limites anteriores ao iniciar e grava automaticamente ao concluir; não é um ajuste temporário. Não interrompa o procedimento. O protocolo foi documentado e testado pelo projeto xboxctl no firmware 5.23.6.0; esta implementação WebUSB foi testada apenas com pacotes capturados de referência e casos sintéticos, ainda não em hardware. Não altera firmware.

Xbox One e Elite: conexão GIP, leitura de entradas e consulta experimental de limites. O comando de início está bloqueado por VID/PID; não há implementação validada do método alternativo de calibração desses modelos. Continue usando DriftGuard para Xbox One. Exportação de log de comunicação disponível.

Referências: [xboxctl (0BSD)](https://github.com/bb441db/xboxctl), [protocolo](https://xboxctl.bb441db.dev/protocol/#stick-calibration) e [MS-GIPUSB](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gipusb/e7c90904-5e21-426e-b9ad-d82adeee0dbc).

## Publicação

Settings → Pages → Deploy from a branch → main → /(root) → Save.

## PS3
Instale [DsHidMini](https://github.com/nefarius/DsHidMini). Para teste básico, use XInput. Para pressão, tente SDF com Digital + Analogue, deadzones desativadas e Chrome/Edge desktop. WebHID experimental; depende da exposição dos relatórios pelo driver. Bluetooth requer configuração compatível com BthPS3.

Referências: [descritor SDF](https://github.com/nefarius/DsHidMini/blob/master/driver/HID/01_SDF_Col1_GamePad.h), [conversão](https://github.com/nefarius/DsHidMini/blob/master/driver/DsHid.c).

## Validação

Testes sintéticos do decodificador, cálculo radial, diagnóstico dos quatro eixos, identificação dos oito layouts, estados visuais do DS4/DS5 e protocolos simulados de calibração passaram. Os testes simulados incluem finalização dupla do Edge, limites de 12 bits, gravação e tentativas de restauração da proteção após falha. Esses testes não substituem validação física, inclusive gravação persistente, reconexão, pressão gradual, vibração e compatibilidade entre revisões de hardware/firmware. Métricas representam dados do navegador, não medições elétricas.
