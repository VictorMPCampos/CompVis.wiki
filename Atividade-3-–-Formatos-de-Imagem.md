Victor M. P. Campos – 32129701 – 10389075 

Formato JPEG 

Seções principais: 

Cabeçalho JPEG (SOI): 

* Identifica o arquivo como JPEG. 

* Contém informações sobre a versão do padrão JPEG usado. 

* Indica se a imagem foi codificada com Huffman ou aritmética. 

Marcadores de Aplicação (APP): 

* Armazenam informações adicionais sobre a imagem, como data e hora da captura, configurações da câmera e comentários. 

* Opcionais e não afetam a decodificação da imagem. 

Marcadores de Quantização (DQT): 

* Definem as tabelas de quantização usadas para comprimir os dados da imagem. 

* As tabelas de quantização controlam o nível de compactação e a qualidade da imagem. 

Marcadores de Início da Imagem (SOI): 

* Indicam o início dos dados da imagem. 

* Pode haver vários marcadores SOI para imagens com múltiplas varreduras. 

Dados da Imagem: 

* Contêm os dados da imagem compactados. 

* Divididos em blocos de 8x8 pixels. 

* Cada bloco é comprimido usando DCT e codificação Huffman ou aritmética. 

Marcadores de Fim da Imagem (EOI): 

* Indicam o fim da imagem. 

Segmento de Marcador de Comentário (COM): 

* Armazena comentários textuais sobre a imagem. 

* Opcional e não afeta a decodificação da imagem. 

 

Fontes: 

* "Encyclopedia of Graphics File Formats" (Murray e vanRyper, 1996) 