# UPStation Gamepad Inspector

Beta 0.8.0 — ferramentas de diagnóstico e calibração local no navegador.

- [Testador de controles](https://lucasmelo735-lgtm.github.io/gamepad-inspector/)
- [Calibração PlayStation](https://lucasmelo735-lgtm.github.io/gamepad-inspector/calibration-playstation.html)

## Diagnóstico

Teste livre via Gamepad API, desenho interativo, desvio central ao vivo, medição opcional de repouso/jitter, circularidade, vibração quando suportada e relatório JSON. O diagnóstico guiado por eixo foi removido após feedback de bancada: uma classificação inconclusiva não ajuda a avaliar drift. Nenhum teste prévio é obrigatório.

## Calibração PlayStation — experimental

Use Chrome ou Edge desktop, HTTPS, USB e controles originais. Desative Bluetooth e feche outros calibradores. No DualSense Edge, mantenha ambos os módulos conectados. Não interrompa uma gravação.

| Modelo | Centro e amplitude | Ajuste fino | Gravação permanente |
|---|---|---|---|
| DualShock 4 V1/V2 | Sim | Não | Sim |
| DualSense | Sim | 16 bits | Sim |
| DualSense Edge | Sim | 12 bits | Sim, com intervenção física nos módulos |

Fluxo simplificado, inspirado no DualShock Tools: conectar por USB → Calibrar centro → Calibrar amplitude → girar ambos os analógicos pelas bordas → Concluir amplitude → conferir no gráfico → Salvar no controle. A conclusão de amplitude não depende de cobertura mínima, temporizador, oito direções ou caixa de confirmação adicional; a aceitação continua dependendo da resposta HID real. O comando de início/fim é específico para DS4, DualSense e Edge. A captura gráfica de trajetória durante a amplitude é informativa.

Ajuste fino (DualSense/Edge): leitura automática ao abrir, escolha do analógico, modo centro ou bordas, passos incrementais e aplicação temporária por clique. Os limites são parâmetros brutos, não porcentagens. A gravação permanente é separada e exige uma confirmação. No Edge, a foto original do jumper aparece quando conectado, com confirmação explícita do desbloqueio físico dos dois módulos (1,8 V no TP adequado, conforme a revisão e a [documentação com fotos](https://github.com/lewy20041/Dualsense_Edge_Modules_Callibration)). O software não detecta o jumper. Após gravar, desligue e reconecte para verificar persistência. Se uma operação falhar, não repita automaticamente. A compatibilidade de firmware e a persistência ainda exigem teste físico.

Referência dos protocolos e ilustrações DS4/DS5: [DualShock Tools](https://github.com/dualshock-tools/dualshock-tools.github.io), licença MIT, copyright 2024 the_al; aviso integral nas páginas.

## Calibração Xbox — experimental
[Calibrador Xbox](https://lucasmelo735-lgtm.github.io/gamepad-inspector/calibration-xbox.html)

WebUSB/GIP via USB; Windows exige WinUSB no dispositivo correto (Zadig). Interface simplificada: conectar, selecionar componente e calibrar; consulta dos limites e logs ficam em Avançado. A sondagem de compatibilidade precede a confirmação única de calibração. Feche Xbox Accessories e outros aplicativos e restaure o driver original depois. Xbox Series (045E:0B12): procedimento de calibração original com seleção individual de analógico ou gatilho, consulta dos limites, movimento guiado e leitura do estado do firmware. O firmware apaga os limites anteriores ao iniciar e grava automaticamente ao concluir; não é um ajuste temporário. Não interrompa o procedimento. O protocolo foi documentado e testado pelo projeto xboxctl no firmware 5.23.6.0; esta implementação WebUSB foi testada apenas com pacotes capturados de referência e casos sintéticos, ainda não em hardware. Não altera firmware.

Xbox One e Elite: conexão GIP, leitura de entradas e consulta experimental de limites. O comando de início está bloqueado por VID/PID; não há implementação validada do método alternativo de calibração desses modelos. Continue usando DriftGuard para Xbox One. Exportação de log de comunicação disponível.

Referências: [xboxctl (0BSD)](https://github.com/bb441db/xboxctl), [protocolo](https://xboxctl.bb441db.dev/protocol/#stick-calibration) e [MS-GIPUSB](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gipusb/e7c90904-5e21-426e-b9ad-d82adeee0dbc).

## Publicação

Settings → Pages → Deploy from a branch → main → /(root) → Save.

## PS3
Instale [DsHidMini](https://github.com/nefarius/DsHidMini). Para teste básico, use XInput. Para pressão, tente SDF com Digital + Analogue, deadzones desativadas e Chrome/Edge desktop. WebHID experimental; depende da exposição dos relatórios pelo driver. Bluetooth requer configuração compatível com BthPS3.

Referências: [descritor SDF](https://github.com/nefarius/DsHidMini/blob/master/driver/HID/01_SDF_Col1_GamePad.h), [conversão](https://github.com/nefarius/DsHidMini/blob/master/driver/DsHid.c).

## Validação

Testes sintéticos do decodificador SDF, cálculo radial, identificação dos layouts, estados visuais do DS4/DS5 e protocolos simulados passaram nas versões anteriores. Na v0.8.0, verificação de sintaxe/IDs e ausência do código de diagnóstico guiado; simulação do início e da conclusão da amplitude para DS4, DualSense e Edge, rejeição de resposta inválida e interface com eixo travado sem bloqueio de finalização. Os testes não substituem validação física de comunicação, calibração, persistência, pressão gradual, vibração e compatibilidade entre revisões de hardware/firmware. Métricas representam dados do navegador, não medições elétricas.


## Atalhos de driver Windows (0.9.1)

Na calibração Xbox, **Instalar WinUSB (Zadig)** baixa o Zadig oficial portátil; selecione o controle pelo VID/PID e confirme a instalação. **Restaurar driver Microsoft** baixa `drivers/restaurar-driver-xbox.cmd`. Execute como administrador depois de fechar a sessão. O auxiliar experimental exige exatamente um controle USB da lista de PIDs suportados, verifica o serviço WinUSB e o INF atual, pede confirmação, revalida o dispositivo e usa a API Windows DiRollbackDriver para restaurar o driver anterior, quando disponível. Não desinstala pacotes à força, não altera políticas de segurança, não reinicia automaticamente e não afirma que restaurou o driver Microsoft sem consultar o serviço/provedor. Se não houver backup, selecione manualmente o driver Microsoft Xbox no Gerenciador de Dispositivos. O navegador não instala nem restaura drivers por si só. O código foi revisado estaticamente; execução real no Windows ainda pendente.
