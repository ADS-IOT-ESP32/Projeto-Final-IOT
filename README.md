# Estação Meteorológica IoT com NodeMCU ESP8266
 
Projeto final da disciplina de **Internet das Coisas (IoT)**.
 
## Descrição
 
Estação meteorológica construída com a placa **NodeMCU ESP8266** (kit Iniciante IoT v2.3 da Casa da Robótica). Ela mede:
 
- **Umidade** do ar (%)
- **Temperatura** (°C)
- **Pressão relativa** (hPa), ajustada ao nível do mar
- **Pressão absoluta** (hPa), a pressão real no local
- **Qualidade do ar** (PPM)
- **Detecção de chuva**, com alarme sonoro e luminoso
Os dados aparecem no **Monitor Serial** da Arduino IDE a cada 3 segundos e são enviados à nuvem pelo **ThingSpeak** a cada 20 segundos, onde ficam disponíveis em gráficos que podem ser acessados de qualquer lugar.

## Apresentação do Projeto

A apresentação reúne os principais aspectos do projeto, incluindo
sua motivação, objetivos, componentes utilizados, funcionamento da
estação meteorológica e aplicação no monitoramento das condições
climáticas para o cultivo do cajueiro.

[Acessar apresentação do projeto no Canva](https://canva.link/vch1d6bbwkzaxcm)
 
## Equipe
 
- Aurelice
- Carlos Anderson
- José Talyson
- Pedro Willy
- Yngrid

## Componentes
 
| Componente | Função |
|---|---|
| NodeMCU ESP8266 | Microcontrolador com Wi-Fi |
| DHT11 | Umidade e temperatura |
| BMP180 | Pressão atmosférica |
| MQ-135 | Qualidade do ar |
| Sensor de chuva | Detecta a presença de água |
| LED | Alerta visual de chuva |
| Buzzer piezo | Alerta sonoro de chuva |
| Protoboard e jumpers | Montagem do circuito |
 
## Ligações
 
| Sensor / componente | Pino do NodeMCU |
|---|---|
| DHT11 (dados) | D4 |
| MQ-135 (saída analógica) | A0 |
| Sensor de chuva (saída digital) | D5 |
| LED de alerta | D6 |
| Buzzer | D7 |
| BMP180 (SDA) | D2 |
| BMP180 (SCL) | D1 |
 
> Todos os componentes devem compartilhar o mesmo **GND**. O pino **A0** aceita no máximo **3,3 V**.
 
## Passo a passo: configurando a Arduino IDE
 
### 1. Instalar a Arduino IDE
Baixe e instale: https://www.arduino.cc/en/Main/Software#download
 
### 2. Instalar o driver da placa (se necessário)
Se o computador não reconhecer o NodeMCU, instale o driver **CP210x**:
- Página: https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
- Download direto (Windows): [CP210x Windows Drivers](https://www.silabs.com/documents/public/software/CP210x_Windows_Drivers.zip)
### 3. Adicionar o suporte à placa ESP8266
1. Abra a Arduino IDE e vá em **Arquivo > Preferências**.
2. No campo **"URLs adicionais para gerenciadores de placas"**, cole:
```
http://arduino.esp8266.com/stable/package_esp8266com_index.json
```
3. Clique em **OK**.
### 4. Instalar o pacote da placa
1. Vá em **Ferramentas > Placa > Gerenciador de placas**.
2. Pesquise por **esp8266** e instale o pacote **esp8266** (da ESP8266 Community).
### 5. Selecionar a placa e a porta
1. Conecte o NodeMCU ao computador com o **cabo USB**.
2. Vá em **Ferramentas > Placa** e escolha **NodeMCU 1.0 (ESP-12E Module)**.
3. Vá em **Ferramentas > Porta** e selecione a porta em que a placa foi detectada (ex.: `COM3` no Windows).
### 6. Instalar as bibliotecas
Vá em **Sketch > Incluir Biblioteca > Gerenciar Bibliotecas** e instale:
 
| Biblioteca | Autor |
|---|---|
| **DHT sensor library** | Adafruit |
| **Adafruit Unified Sensor** | Adafruit |
| **SparkFun BMP180** (`SFE_BMP180.h`) | SparkFun |
 
> As bibliotecas `ESP8266WiFi` e `Wire` já vêm com o pacote da placa.
 
## Passo a passo: configurando o ThingSpeak
 
### 1. Criar conta e canal
1. Crie uma conta em https://thingspeak.com.
2. Clique em **Channels > My Channels > New Channel**.
3. Dê um nome ao canal e crie **6 fields**.
### 2. Configurar os fields
Em cada gráfico, clique no ícone de lápis (✏️) e personalize:
 
| Field | Título | Eixo Y (Y-axis) | Cor |
|---|---|---|---|
| 1 | Umidade | Umidade (%) | `#ff0000` |
| 2 | Temperatura | Temperatura (°C) | `#409fff` |
| 3 | Pressão relativa | Pressão relativa (hPa) | `#f0eb00` |
| 4 | Pressão absoluta | Pressão absoluta (hPa) | `#7d7979` |
| 5 | Qualidade do ar | Qualidade do ar (ppm) | `#23c48e` |
| 6 | Detector de chuva | Detector de chuva | `#8470ff` |
 
> **A ordem dos fields precisa ser exatamente esta**, pois o código envia cada dado para um field específico.
 
### 3. Adicionar o widget de chuva
1. No canal, clique em **Add Widgets** e escolha **Lamp Indicator**.
2. Configure:
   - **Name:** Detector de chuva
   - **Field:** Field 6
   - **Condition:** se o Field 6 for igual a `0` (`is equal to 0`), a lâmpada fica **ligada**.
### 4. Pegar a chave de API
1. No canal, abra a aba **API Keys**.
2. Copie a **Write API Key**.
### 5. (Opcional) Tornar o canal público
Na aba **Sharing**, escolha **Share channel view with everyone**. Qualquer pessoa poderá ver os gráficos usando o **Channel ID** (o código do canal) no endereço `https://thingspeak.com/channels/SEU_CHANNEL_ID`.
 
## Executando o projeto
 
1. Abra a Arduino IDE e cole o código do projeto (arquivo `.ino`).
2. Edite as configurações no início do código:
```cpp
#define STASSID "nome da rede Wi-Fi"
#define STAPSK "senha da rede Wi-Fi"
String apiKey = "APIKEY";   // sua Write API Key do ThingSpeak
```
   > O ESP8266 só conecta em redes Wi-Fi de **2,4 GHz**.
3. (Opcional) Ajuste `ALTITUDE` para a altitude do seu local, em metros. Ela é usada no cálculo da pressão relativa.
4. Clique em **Carregar** (seta →) para enviar o código à placa.
5. Abra o **Monitor Serial** (**Ferramentas > Monitor Serial**) e selecione **115200 baud**.
6. Aguarde a conexão com o Wi-Fi. A cada 3 segundos você verá o relatório dos sensores, e a cada 20 segundos a mensagem de envio ao ThingSpeak:
```
----------------------------------------------
Temperatura (DHT11): 27.5 °C
Umidade Relativa:    62.0 %
Pressão Absoluta:    1001.2 hPa
Pressão Relativa:    1014.0 hPa
Qualidade do Ar:     420.3 PPM
Status do Tempo:     Sem Chuva [NÃO]
Wi-Fi:               Conectado
----------------------------------------------
 
[ThingSpeak] Enviando dados...
[ThingSpeak] OK! Registro nº 123
```
 
7. Abra o seu canal no ThingSpeak para acompanhar os gráficos em tempo real.
## Solução de problemas
 
| Problema | O que verificar |
|---|---|
| A porta não aparece em **Ferramentas > Porta** | Instale o driver CP210x e troque o cabo USB (alguns só carregam, sem transmitir dados) |
| Erro de compilação sobre `SFE_BMP180.h` ou `DHT.h` | Instale as bibliotecas indicadas no passo 6 |
| Monitor Serial com caracteres estranhos | Ajuste a velocidade para **115200 baud** |
| `Não foi possível conectar ao Wi-Fi` | Confira nome e senha da rede e se ela é de 2,4 GHz |
| `dados não aceitos` no ThingSpeak | Confira a Write API Key e lembre que o plano gratuito exige no mínimo 15 s entre envios |
| `Falha na leitura do BMP180` | Confira as ligações de SDA (D2) e SCL (D1) |
| `DHT11: Falha na leitura!` | Confira o fio de dados no pino D4 e a alimentação |
 
## Observações
 
- O valor de **PPM** do MQ-135 é uma **estimativa**, útil para acompanhar variações (o ar melhorou ou piorou). Não substitui um medidor calibrado.
- A constante `R0` no código depende de cada sensor e pode ser recalibrada em ar limpo.
- **Não publique sua Write API Key nem a senha do Wi-Fi** em repositórios públicos. Remova esses dados antes de compartilhar o código.
- Projeto testado e aprovado com **NodeMCU ESP8266**.

## Demonstração do Projeto

Registros da montagem e dos testes realizados com a estação
meteorológica IoT.

### Protótipo desenvolvido

<p align="center">
  <img src="./imagens/prototipo.png" width="280">
</p>

<p align="center">
  <em>Montagem do circuito com NodeMCU ESP8266 e sensores.</em>
</p>

### Testes de funcionamento

<table align="center">
  <tr>
    <td align="center">
      <img src="./imagens/chuva_n_detectada.png" width="250">
    </td>
    <td align="center">
      <img src="./imagens/chuva_detectada.png" width="250">
    </td>
  </tr>
  <tr>
    <td align="center"><b>Sem chuva</b></td>
    <td align="center"><b>Chuva detectada</b></td>
  </tr>
</table>

Os testes demonstram o monitoramento das variáveis
meteorológicas e a identificação da presença de chuva,
com atualização das informações no Monitor Serial
da Arduino IDE.

## Referências

**1. Cultivo do caju (justificativa da escolha do cajueiro)**

Esta referência se justifica porque a equipe precisava medir as condições de clima e indicar se elas eram favoráveis ao pé de caju.

> [DIAS DE ARAUJO GUIMARÃES, Tiago]. **[OBTENÇÃO DE CAJU SECO UTILIZANDO SECADOR SOLAR FABRICADO PELA UTILIZAÇÃO DE SUCATAS DE LUMINÁRIAS]**. [Natal]: Universidade Federal do Rio Grande do Norte, [2023]. Disponível em: https://repositorio.ufrn.br/server/api/core/bitstreams/c1e4c3e1-ee7a-4008-be95-ccc207d6618a/content.

**2. Pesquisa científica sobre estação meteorológica com IoT**

Este artigo foi escolhido por usar a mesma base tecnológica do projeto: o microcontrolador ESP8266 NodeMCU enviando dados de sensores meteorológicos para a plataforma ThingSpeak, com comparação dos resultados com uma estação de referência.

> ARAÚJO, J. L. P. de; RODRIGUES, C. C.; CHASE, O. A.; SILVA, K. P. da; NUNES, H. G. G. C.; BEIRÃO, A. T. M. **Desenvolvimento e implementação de uma estação meteorológica automática embarcada baseada em tecnologia IoT**. *Nativa*, Sinop, v. 12, n. 1, p. 80-89, 2024. DOI: 10.31413/nativa.v12i1.16796. Disponível em: https://periodicoscientificos.ufmt.br/ojs/index.php/nativa/article/view/16796.

**3. Kit utilizado na montagem**

> CASA DA ROBÓTICA. **Kit Iniciante IoT – Estação Meteorológica com NODEMCU ESP8266** (Kit IoT Iniciante – Estação Meteorológica com NodeMCU ESP8266, v2.3).
