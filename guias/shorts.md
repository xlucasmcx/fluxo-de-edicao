# Shorts a partir do vídeo longo

Uma etapa opcional, depois da última etapa do vídeo longo: escolhe trechos que funcionam sozinhos, reenquadra para 9:16, legenda e entrega. Para Shorts gravados na vertical, use o fluxo normal com o formato 9:16 e pule a escolha de trechos.

Regras da plataforma mudam (duração máxima, o que conta como Short, música com direitos): pesquise na hora. Hoje, um vídeo vertical ou quadrado de até 3 minutos vira Short sozinho; um 16:9 nunca vira.

## 1. Escolher os trechos (o Claude decide pelo texto)
- Parte da transcrição por frase e dos cortes **aprovados** do vídeo longo. Não reabre takes descartados, salvo se a pessoa pedir.
- **Funciona sozinho:** a ideia se entende sem o resto do vídeo. Fora: "como eu falei antes", "vamos ver isso daqui a pouco", referência a algo que só aparece no longo.
- **Gancho no primeiro segundo:** o trecho começa na frase mais forte (a promessa, o resultado, a pergunta), não na introdução. Pode reordenar frases do mesmo assunto, desde que o sentido não mude.
- **Fim que fecha:** termina numa conclusão ou num corte seco que convida a ver de novo. Nada de terminar no meio de um raciocínio.
- **Proposta numerada** (`sh01`, `sh02`…): começo e fim, a frase de gancho, a duração e uma linha sobre por que funciona. A pessoa escolhe quais seguem. Sugira poucos e bons, não um para cada minuto.

## 2. Reenquadrar de 16:9 para 9:16
- **Resolução:** de um 1080p horizontal, a janela 9:16 tem ~608 × 1080 pixels; para virar 1080 × 1920 é ampliada ~1,8 vez e fica mole. Com material 4K, a janela já tem ~1215 × 2160 e não perde nitidez. Avise a pessoa antes, uma vez, com o número.
- **Seguir o rosto:** o mesmo detector da etapa de câmera (ex.: YuNet, com o resultado em cache). A janela anda suave, com amortecimento; ela não pode tremer a cada quadro nem dar saltos. Rosto parado → janela parada.
- **Olhos a ~35% da altura** da janela, com espaço em cima (o mesmo cuidado da etapa de câmera).
- **Gravação de tela ou imagem larga:** não dá para seguir rosto. Opções: tela em cima e rosto embaixo (dividido), ou a tela inteira com fundo desfocado. Pergunte qual o perfil prefere.
- Os zooms do vídeo longo **não** são copiados: o enquadramento vertical já muda a escala. Ênfases novas, se houver, seguem as curvas da etapa de câmera.

## 3. Legendas e textos
- Legenda queimada, grande, poucas palavras por vez, sincronizada pelo tempo por palavra. A palavra de ênfase pode mudar de cor (cores e fonte vêm do perfil).
- **Zonas seguras:** a interface do Shorts cobre o rodapé (título, canal) e a lateral direita (botões). Legendas e textos ficam na faixa do meio, longe dessas bordas. Confira as medidas atuais e teste num envio não listado.
- **Animações:** não estique as horizontais. Renderize versões 9:16 da mesma composição no HyperFrames, com o layout pensado para a vertical.

## 4. Som
- Mesmo tratamento de voz do vídeo longo e o mesmo alvo de loudness (ex.: −14 LUFS integrados).
- Efeitos sonoros: os do longo servem se a imagem continuar a mesma; um texto ou animação novo pede som novo.
- Música com direitos pode limitar a duração ou a monetização do Short: confira a regra atual antes de usar.

## 5. Entrega
- **Pelo programa de edição:** uma timeline 1080 × 1920 por Short, com o reenquadramento em keyframes de escala e posição. Formato vertical no XML é novo para o fluxo: faça o teste curto antes (ver `entrega-no-editor.md`).
- **Sem programa (mais simples para Shorts):** o Claude renderiza o MP4 1080 × 1920 direto com FFmpeg (caminho C), com legenda e animações já queimadas.
- Nome com versão: `<projeto>_sh01_v01.mp4`. Nunca sobrescrever.
- Revisão por número: "sh02 começa na frase seguinte", "sh03 legenda mais alta".
