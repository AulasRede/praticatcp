# Laboratório: Análise do TCP Handshaking e Controle de Fluxo com Wireshark

## 📋 Índice
- [Objetivos](#objetivos)
- [Pré-requisitos](#pré-requisitos)
- [Fundamentação Teórica](#fundamentação-teórica)
- [Materiais Necessários](#materiais-necessários)
- [Procedimentos](#procedimentos)
- [Entregáveis](#entregáveis)
- [Referências](#referências)

---

## 🎯 Objetivos

Ao final desta atividade prática, você será capaz de:

1. Capturar e analisar pacotes TCP em tempo real utilizando o Wireshark
2. Identificar e compreender o processo de **TCP Three-Way Handshake**
3. Analisar os campos importantes do cabeçalho TCP
4. Compreender os mecanismos de controle de fluxo do protocolo TCP
5. Aplicar filtros de visualização para análise específica de tráfego de rede

---

## 📚 Pré-requisitos

- Conhecimentos básicos de redes de computadores
- Noções sobre o modelo TCP/IP
- Familiaridade com conceitos de protocolo TCP
- Permissões de administrador no computador para instalação do Wireshark

---

## 📖 Fundamentação Teórica

### O Protocolo TCP (Transmission Control Protocol)

O **TCP** é um protocolo da camada de transporte que oferece comunicação confiável e orientada à conexão. Suas principais características incluem:

- **Orientado à conexão**: estabelece uma conexão antes de transmitir dados
- **Confiabilidade**: garante a entrega dos dados através de confirmações (ACK)
- **Controle de fluxo**: evita sobrecarga do receptor
- **Controle de congestionamento**: adapta-se às condições da rede
- **Ordem dos dados**: mantém a sequência correta dos segmentos

### TCP Three-Way Handshake

O **Three-Way Handshake** é o processo de estabelecimento de conexão TCP, composto por três etapas:

#### 1️⃣ **SYN (Synchronize)**
- O cliente envia um segmento SYN ao servidor
- Contém um número de sequência inicial (ISN - Initial Sequence Number)
- Flags: `SYN=1`
- Solicita o estabelecimento da conexão

#### 2️⃣ **SYN-ACK (Synchronize-Acknowledge)**
- O servidor responde com SYN-ACK
- Confirma o recebimento do SYN do cliente (ACK)
- Envia seu próprio número de sequência inicial
- Flags: `SYN=1, ACK=1`
- Número ACK = número de sequência do cliente + 1

#### 3️⃣ **ACK (Acknowledge)**
- O cliente confirma o recebimento do SYN-ACK
- Flags: `ACK=1`
- Número ACK = número de sequência do servidor + 1
- A conexão está estabelecida e os dados podem ser transmitidos

```
Cliente                                    Servidor
   |                                          |
   |  ───────────  SYN (seq=x)  ───────────> |
   |                                          |
   |  <─────── SYN-ACK (seq=y, ack=x+1) ──── |
   |                                          |
   |  ──────────  ACK (ack=y+1)  ──────────> |
   |                                          |
   |          CONEXÃO ESTABELECIDA            |
```

### Controle de Fluxo no TCP

O controle de fluxo é um mecanismo fundamental do TCP que evita que o transmissor envie dados mais rapidamente do que o receptor pode processar. Os principais conceitos são:

#### **Window Size (Janela de Recepção)**
- Define a quantidade de bytes que o receptor pode aceitar
- Anunciada no campo "Window" do cabeçalho TCP
- Dinâmica: ajustada conforme a capacidade do buffer do receptor
- Medida em bytes

#### **Sliding Window (Janela Deslizante)**
- Mecanismo que permite o envio de múltiplos segmentos sem esperar ACK individual
- Aumenta a eficiência da transmissão
- A janela "desliza" à medida que ACKs são recebidos

#### **Campos Relevantes do Cabeçalho TCP**

- **Sequence Number (32 bits)**: identifica o primeiro byte de dados no segmento
- **Acknowledgment Number (32 bits)**: próximo byte esperado (quando ACK=1)
- **Window Size (16 bits)**: tamanho da janela de recepção em bytes
- **Flags**: 
  - `SYN`: sincronização/estabelecimento de conexão
  - `ACK`: confirmação
  - `FIN`: finalização da conexão
  - `PSH`: dados devem ser enviados imediatamente à aplicação
  - `RST`: reset da conexão

#### **Exemplo de Controle de Fluxo**

```
Transmissor                               Receptor (Window=4000)
     |                                          |
     |  ──── Dados (seq=1000, len=1000) ────>  |
     |  ──── Dados (seq=2000, len=1000) ────>  |
     |                                          |
     |  <──── ACK=3000, Window=2000 ────────   | (Buffer parcialmente cheio)
     |                                          |
     |  ──── Dados (seq=3000, len=1000) ────>  |
     |                                          |
     |  <──── ACK=4000, Window=4000 ────────   | (Buffer liberado)
```

### Por que o Controle de Fluxo é Importante?

1. **Previne perda de dados**: evita overflow no buffer do receptor
2. **Otimiza desempenho**: adapta a taxa de transmissão à capacidade do receptor
3. **Usa recursos eficientemente**: não desperdiça banda com retransmissões desnecessárias

---

## 🛠️ Materiais Necessários

- Computador com sistema operacional Windows, Linux ou macOS
- Conexão com a Internet
- Wireshark (última versão disponível)
- Navegador web

---

## 🔬 Procedimentos

### Etapa 1: Instalação do Wireshark

1. Acesse o site oficial: [https://www.wireshark.org/download.html](https://www.wireshark.org/download.html)

2. Baixe a versão apropriada para seu sistema operacional:
   - **Windows**: baixe o instalador `.exe`
   - **macOS**: baixe o arquivo `.dmg`
   - **Linux**: use o gerenciador de pacotes (apt, yum, dnf) ou baixe o pacote

3. Execute o instalador e siga as instruções na tela

4. **Durante a instalação no Windows**: quando solicitado, instale também o **Npcap** (necessário para captura de pacotes)

5. Após a instalação, abra o Wireshark para verificar se está funcionando corretamente

---

### Etapa 2: Descobrir o IP do Site Alvo

1. Acesse o site: [https://dnswatch.info](https://dnswatch.info)

2. No campo de busca, digite: `www.emporionovaera.com.br`

3. O site retornará informações de DNS, incluindo o endereço IP associado ao domínio

4. **Anote o endereço IP** que será usado nas próximas etapas

5. **Alternativa via linha de comando**:
   - **Windows**: Abra o CMD e execute: `nslookup www.emporionovaera.com.br`
   - **Linux/macOS**: Abra o terminal e execute: `dig www.emporionovaera.com.br` ou `nslookup www.emporionovaera.com.br`

> **📸 EVIDÊNCIA 1**: Capture a tela mostrando o IP descoberto (seja pelo site dnswatch.info ou pelo comando)

---

### Etapa 3: Iniciar a Captura no Wireshark

1. Abra o **Wireshark**

2. Selecione a interface de rede ativa:
   - Geralmente é a interface com tráfego visível (gráfico com atividade)
   - Pode ser: `Wi-Fi`, `Ethernet`, `en0`, `wlan0`, etc.

3. Clique no **ícone de barbatana azul** (Start Capturing Packets) ou pressione `Ctrl+E`

4. Aguarde alguns segundos para iniciar a captura

---

### Etapa 4: Gerar Tráfego TCP

1. Com o Wireshark capturando, abra seu navegador web

2. **Limpe o cache do navegador** para forçar novas conexões:
   - **Chrome/Edge**: `Ctrl+Shift+Delete`
   - **Firefox**: `Ctrl+Shift+Delete`

3. Digite na barra de endereços: `http://www.emporionovaera.com.br/`

4. Aguarde o carregamento completo da página

5. Retorne ao Wireshark

---

### Etapa 5: Aplicar Filtro de Visualização

1. No Wireshark, **pare a captura**: clique no botão vermelho **Stop** ou pressione `Ctrl+E`

2. Na barra de filtro (Display Filter), no topo da janela, digite:
   ```
   ip.addr == XXX.XXX.XXX.XXX
   ```
   Substitua `XXX.XXX.XXX.XXX` pelo IP que você descobriu na Etapa 2

3. Pressione `Enter` para aplicar o filtro

4. Agora você visualiza apenas os pacotes trocados entre seu dispositivo e o site

5. **Dica**: Para filtrar apenas pacotes TCP, você pode usar:
   ```
   ip.addr == XXX.XXX.XXX.XXX && tcp
   ```

> **📸 EVIDÊNCIA 2**: Capture a tela mostrando o filtro aplicado e os pacotes filtrados

---

### Etapa 6: Identificar o Primeiro Pacote do Handshake (SYN)

1. Examine a lista de pacotes capturados

2. Na coluna **Info**, procure por pacotes com a descrição contendo `[SYN]`

3. O **primeiro pacote do handshake** será aquele que contém apenas a flag `SYN` (sem ACK)
   - Exemplo na coluna Info: `... [SYN] Seq=0 ...`

4. Clique nesse pacote para selecioná-lo

5. No painel central (Packet Details), expanda as seções:
   - **Internet Protocol Version 4**
   - **Transmission Control Protocol**

> **📸 EVIDÊNCIA 3**: Capture a tela mostrando o pacote SYN selecionado e suas informações detalhadas

---

### Etapa 7: Analisar o Pacote SYN

Com o primeiro pacote (SYN) selecionado, responda:

**a) Qual o IP de origem?**
- Expanda `Internet Protocol Version 4`
- Localize o campo `Source Address` ou `Endereço de origem`
- Este é o IP do seu computador

**Resposta**: _______________

**b) Qual a porta TCP de origem?**
- Expanda `Transmission Control Protocol`
- Localize o campo `Source Port` ou `Porta de origem`
- Este é um número de porta efêmera (geralmente entre 1024 e 65535)

**Resposta**: _______________

**c) Qual o número de sequência (absoluto)?**
- Ainda em `Transmission Control Protocol`
- Localize o campo `Sequence Number (raw)` ou `Número de sequência (absoluto)`
- **Observação**: O Wireshark mostra dois valores:
  - **Relative**: número relativo (geralmente começa em 0)
  - **Raw/Absolute**: número real/absoluto usado no protocolo

**Resposta**: _______________

---

### Etapa 8: Identificar o Segundo Pacote do Handshake (SYN-ACK)

1. Na lista de pacotes, localize o **próximo pacote** após o SYN

2. Na coluna **Info**, procure por: `[SYN, ACK]` ou similar
   - Exemplo: `... [SYN, ACK] Seq=0 Ack=1 ...`

3. Este é o pacote de resposta do servidor

4. Clique nesse pacote para selecioná-lo

5. Expanda novamente as seções:
   - **Internet Protocol Version 4**
   - **Transmission Control Protocol**

> **📸 EVIDÊNCIA 4**: Capture a tela mostrando o pacote SYN-ACK selecionado com suas informações detalhadas

---

### Etapa 9: Analisar o Pacote SYN-ACK

Com o segundo pacote (SYN-ACK) selecionado, responda:

**a) Qual o número de sequência (absoluto)?**
- Em `Transmission Control Protocol`
- Localize `Sequence Number (raw)` ou `Número de sequência (absoluto)`
- Este é o número de sequência inicial do servidor

**Resposta**: _______________

**b) Qual o número de ACK (absoluto)?**
- Ainda em `Transmission Control Protocol`
- Localize `Acknowledgment Number (raw)` ou `Número de confirmação (absoluto)`
- Este valor deve ser igual ao número de sequência do cliente + 1

**Resposta**: _______________

---

### Etapa 10: Observar o Terceiro Pacote (ACK) - Opcional

Para completar sua compreensão do handshake:

1. Localize o **terceiro pacote** (contém apenas a flag `ACK`)

2. Observe que:
   - O número de sequência deste pacote = ACK do pacote SYN-ACK
   - O número ACK deste pacote = número de sequência do SYN-ACK + 1

3. **Conexão estabelecida!** Os próximos pacotes contêm dados HTTP

---

### Etapa 11: Análise do Controle de Fluxo (Complementar)

Para observar o controle de fluxo em ação:

1. Localize pacotes de dados (após o handshake)

2. No painel **Packet Details**, em `Transmission Control Protocol`, observe:
   - **Window Size Value**: tamanho da janela anunciada
   - **Calculated Window Size**: tamanho real considerando o fator de escala
   - **Sequence Number**: número de sequência dos dados
   - **Acknowledgment Number**: confirmação dos dados recebidos

3. Compare os valores de Window Size em diferentes pacotes para observar como o receptor controla o fluxo

4. **Questão para reflexão**: Como o Window Size varia ao longo da conexão? O que isso indica sobre o estado do buffer do receptor?

---

## 📤 Entregáveis

### Formato de Entrega

Submeta um **documento único** na tarefa do TEAMS (Word ou PDF) contendo:

### Conteúdo Obrigatório

1. **Evidências (Capturas de Tela)**:
   - **Evidência 1**: IP descoberto do site
   - **Evidência 2**: Filtro aplicado no Wireshark
   - **Evidência 3**: Primeiro pacote do handshake (SYN)
   - **Evidência 4**: Segundo pacote do handshake (SYN-ACK)

2. **Respostas das Questões**:
   - Etapa 7 (a, b, c): Análise do pacote SYN
   - Etapa 9 (a, b): Análise do pacote SYN-ACK


---

## 📚 Referências

### Documentação Oficial

1. **Wireshark Documentation**
   - User Guide: [https://www.wireshark.org/docs/wsug_html_chunked/](https://www.wireshark.org/docs/wsug_html_chunked/)
   - Display Filters: [https://wiki.wireshark.org/DisplayFilters](https://wiki.wireshark.org/DisplayFilters)

2. **RFC 793 - Transmission Control Protocol**
   - [https://tools.ietf.org/html/rfc793](https://tools.ietf.org/html/rfc793)
   - Documento original que define o protocolo TCP

### Livros Recomendados

3. **KUROSE, James F.; ROSS, Keith W.** *Redes de Computadores e a Internet: Uma Abordagem Top-Down.* 8ª ed. Pearson, 2021.
   - Capítulo 3: Camada de Transporte

4. **TANENBAUM, Andrew S.; WETHERALL, David J.** *Redes de Computadores.* 5ª ed. Pearson, 2011.
   - Capítulo 6: Camada de Transporte

5. **FOROUZAN, Behrouz A.** *Comunicação de Dados e Redes de Computadores.* 4ª ed. McGraw-Hill, 2008.
   - Capítulo 23: Protocolo TCP

### Tutoriais e Vídeos

6. **Wireshark Tutorial for Beginners**
   - [https://www.youtube.com/watch?v=TkCSr30UojM](https://www.youtube.com/watch?v=TkCSr30UojM)

7. **TCP Three-Way Handshake Explained**
   - [https://www.youtube.com/watch?v=LyDqA-dAPW4](https://www.youtube.com/watch?v=LyDqA-dAPW4)

8. **Practical Networking - TCP Flow Control**
   - [https://www.practicalnetworking.net/series/packet-traveling/tcp-flow-control/](https://www.practicalnetworking.net/series/packet-traveling/tcp-flow-control/)

### Ferramentas Complementares

9. **TCP/IP Illustrated - Online Tools**
   - [https://www.tcpipguide.com/](https://www.tcpipguide.com/)

10. **PacketLife - Cheat Sheets**
    - [https://packetlife.net/library/cheat-sheets/](https://packetlife.net/library/cheat-sheets/)

---

## 💡 Dicas Importantes

- **Problemas de permissão no Wireshark?**
  - No Windows: execute como Administrador
  - No Linux: adicione seu usuário ao grupo wireshark: `sudo usermod -aG wireshark $USER`

- **Não consegue ver pacotes?**
  - Verifique se selecionou a interface de rede correta
  - Certifique-se de que o Npcap (Windows) ou libpcap (Linux/Mac) está instalado

- **Muitos pacotes na tela?**
  - Use filtros de visualização para focar no que importa
  - Experimente: `tcp.flags.syn == 1` para ver apenas pacotes com flag SYN

- **Quer aprender mais?**
  - Experimente capturar outros protocolos: HTTP, DNS, HTTPS
  - Analise diferentes tipos de tráfego de rede

**Bom trabalho e boa análise! 🔍📡**

---

*Última atualização: Outubro de 2025*
