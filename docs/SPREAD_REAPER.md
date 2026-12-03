# SPREAD no REAPER para Windows x64

Se já usa o Zezo MultiStomp com seis slots e botão **Carregar**, abra essa instalação. O pacote experimental inclui também o rack editável com nome **Zezo MultiStomp SPREAD Test**. Extraia o ZIP e copie a pasta inteira `.vst3` para uma pasta de VST3 que o REAPER já escaneia, como `C:\Program Files\Common Files\VST3`.

1. Abra o efeito no REAPER. Na primeira posição livre, clique em **Carregar** e selecione o `SPREAD.ZDL` do pacote.
2. Na primeira importação, o rack pode pedir o **updater oficial da MS-70CDR v2.10** (o arquivo .exe extraído do ZIP) e o **Zig 0.16.0 para Windows x86-64** (aponte para `zig.exe`). Esses arquivos servem para preparar o módulo no PC. Use os links oficiais no fim desta página.
3. Use o projeto em 44.100 Hz para o A/B. Em uma faixa com guitarra mono, deixe Input em `L`. Comece com +12 ms, Human 25%, XOver 130 Hz, Diffuse 100%, Balance 50 e Level 100%. Alterne ±12 ms para conferir a troca da voz atrasada entre L e R.
4. Se o editor recusar a preparação, copie a mensagem exibida na barra de status. Ela identifica a etapa da qualificação que falhou.

O teste de desktop usa a MS-70CDR v2.10 como referência de firmware. Ele serve para ouvir e medir o DSP e mantém a validação do MIDISTOMP 2.0 como teste separado no pedal físico.

[Updater oficial da Zoom](https://zoomcorp.com/en/us/multi-effects/multistomp-pedals/ms-70cdr/ms-70cdr-support/) · [Zig 0.16.0](https://ziglang.org/download/#release-0.16.0) · [Projeto SPREAD](https://github.com/zezohc-rgb/Stereo-Spread-ZDL/pull/1)
