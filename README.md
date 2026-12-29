# Modelos do Abacato

Espelho dos modelos que o app Abacato baixa no aparelho. Cada release é uma versão de um modelo, publicada como release imutável: os arquivos de uma versão nunca mudam, e uma versão nova é outra release.

## kroko-pt-d0472d06

Reconhecimento de fala em português, streaming (Zipformer2 transducer, ONNX), para sherpa-onnx.

Endereço-base: `https://github.com/alexandrereyes/abacato-modelos/releases/download/kroko-pt-d0472d06/`

| Arquivo | Bytes | SHA-256 |
| --- | ---: | --- |
| `encoder.onnx` | 154878660 | `336b9a62fd37d8b94855fcbe0414000aa5f1bd75d4cb907e112bd6b7ef97c52e` |
| `decoder.onnx` | 617488 | `2380832dbb1867779a550aea3948776d6a53ffa1cccd075bb7592ebaf21b7638` |
| `joiner.onnx` | 336817 | `de7afbc23e7e55af7fed85780690b8f883c62b881fe14d546d9677151581962f` |
| `tokens.txt` | 6239 | `ff7e774b59714285d211a524223885fd9884cb878af97635d10042f56dbc56cd` |

### Origem

O modelo é o **Kroko PT Community 64 L Streaming 001**, da Kroko ASR (Banafo), publicado em <https://huggingface.co/Banafo/Kroko-ASR> como `Kroko-PT-Community-64-L-Streaming-001.data` (155839360 bytes, SHA-256 `36c4a92f25c9243cbd8f007cfc624b09986debf2919a1e397891e62e063d0e61`).

Esse arquivo é um contêiner: um cabeçalho JSON e, em seguida, o encoder, o decoder, o joiner e o vocabulário, cada um precedido do seu tamanho. Os quatro arquivos daqui são fatias exatas dele, sem nenhuma alteração nos bytes (o `tokens.txt` mantém os 4 bytes de tamanho do início). Foram obtidos de <https://huggingface.co/kouhxp/sherpa-onnx-streaming-zipformer-pt-kroko> (revisão `d0472d0660a2f6040132e42da37d6906368bcbb7`), onde alguém os separou assim, e conferidos byte a byte contra o arquivo oficial.

### Licença e atribuição

Os modelos Community da Kroko são licenciados pela Kroko ASR (Banafo) sob **CC BY-SA** (Creative Commons Atribuição-CompartilhaIgual), conforme <https://huggingface.co/Banafo/Kroko-ASR>, <https://github.com/kroko-ai/kroko-onnx> e <https://docs.kroko.ai/on-premise/>. A versão da licença não é indicada pelo autor; a versão atual é a 4.0: <https://creativecommons.org/licenses/by-sa/4.0/>.

> "Kroko PT Community 64 L Streaming 001", de Kroko ASR (Banafo), <https://huggingface.co/Banafo/Kroko-ASR>, licenciado sob CC BY-SA. Redistribuído sem alterações no conteúdo, apenas separado do contêiner `.data` original em arquivos ONNX.

Estes arquivos continuam sob a mesma licença CC BY-SA. Este repositório não concede nenhum direito além dela.

## parakeet-ptbr-30s-int8-2c5ebaa2

Reconhecimento de fala em português do Brasil (Parakeet TDT, ONNX, quantizado em int8), para a ONNX Runtime. Lê um trecho inteiro de até 30 s por vez.

Endereço-base: `https://github.com/alexandrereyes/abacato-modelos/releases/download/parakeet-ptbr-30s-int8-2c5ebaa2/`

| Arquivo | Bytes | SHA-256 |
| --- | ---: | --- |
| `encoder-model.int8.onnx` | 654315598 | `2c5ebaa2c0a67ef05cc20e794a0d61006d4733054d1f469b42c2a9aad0e40710` |
| `decoder_joint-model.int8.onnx` | 18309430 | `c6ff05fd0e7babc0fce036421d3cc7f979cb2e64e3a7afcab95b29b39bc03c5d` |
| `nemo128.onnx` | 139764 | `a9fde1486ebfcc08f328d75ad4610c67835fea58c73ba57e3209a6f6cf019e9f` |
| `vocab.txt` | 93939 | `d58544679ea4bc6ac563d1f545eb7d474bd6cfa467f0a6e2c1dc1c7d37e3c35d` |

### Origem

Os arquivos são os de <https://huggingface.co/alefiury/parakeet-tdt-v3-ptBR-30s-onnx> (revisão `467eab0884532adfb9d532c074efa1230962ce34`), sem nenhuma alteração nos bytes. Esse modelo é a conversão para ONNX, com quantização int8, feita por alefiury, de <https://huggingface.co/alexandreacff/parakeet-tdt-v3-ptBR-30s>, o ajuste para o português do Brasil feito por Alexandre Costa Ferro Filho sobre o Parakeet TDT 0.6B v3 da NVIDIA, <https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3>.

### Licença e atribuição

Cada um dos três é publicado pelo seu autor sob **CC BY 4.0** (Creative Commons Atribuição 4.0 Internacional): <https://creativecommons.org/licenses/by/4.0/>.

> "Parakeet TDT 0.6B v3", da NVIDIA, ajustado para o português do Brasil por Alexandre Costa Ferro Filho ("parakeet-tdt-v3-ptBR-30s") e convertido para ONNX por alefiury, licenciado sob CC BY 4.0. Redistribuído sem alterações.

Estes arquivos continuam sob a mesma licença. Este repositório não concede nenhum direito além dela.
