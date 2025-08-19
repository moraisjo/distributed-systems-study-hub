# Laboratório de Desenvolvimento de Aplicações Móveis e Distribuídas
## Roteiro Prático: Comunicação TCP, UDP e Multicast

**Curso:** Engenharia de Software  
**Disciplina:** Laboratório de Desenvolvimento de Aplicações Móveis e Distribuídas  
**Universidade:** Pontifícia Universidade Católica de Minas Gerais - PUC Minas  

---

## Objetivos

**Objetivo Geral:**
Compreender e implementar os principais protocolos de comunicação em rede: TCP, UDP e Multicast, analisando suas características, vantagens e aplicações práticas.

**Objetivos Específicos:**
- Implementar comunicação cliente-servidor usando protocolo TCP
- Desenvolver aplicações de comunicação usando protocolo UDP
- Configurar e utilizar comunicação multicast
- Comparar o comportamento dos diferentes protocolos
- Analisar aspectos de confiabilidade, performance e casos de uso

---

## Fundamentação Teórica

### Protocolo TCP (Transmission Control Protocol)
O TCP é um protocolo de transporte confiável e orientado à conexão. Principais características:
- **Confiabilidade:** Garante a entrega e ordem das mensagens
- **Controle de fluxo:** Evita sobrecarga do receptor
- **Detecção e correção de erros**
- **Overhead maior** devido aos mecanismos de controle

### Protocolo UDP (User Datagram Protocol)
O UDP é um protocolo de transporte sem conexão e não confiável. Principais características:
- **Simplicidade:** Menor overhead de processamento
- **Velocidade:** Transmissão mais rápida
- **Sem garantias:** Não garante entrega nem ordem
- **Ideal para:** Streaming, jogos online, DNS

### Multicast
Comunicação de um-para-muitos, onde uma mensagem é enviada para múltiplos destinatários simultaneamente:
- **Eficiência:** Uma transmissão atinge múltiplos receptores
- **Grupos multicast:** Identificados por endereços IP específicos
- **Aplicações:** Videoconferência, streaming de mídia, atualizações de software

---

## Códigos Fonte Utilizados

### TCPServer.java

```java
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.EOFException;
import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;

public class TCPServer {
	public static void main(String args[]) {

		ServerSocket listenSocket = null;

		try {
			// Porta do servidor
			int serverPort = 7896;

			// Fica ouvindo a porta do servidor esperando uma conexao.
			listenSocket = new ServerSocket(serverPort);
			System.out.println("Servidor: ouvindo porta TCP/" + serverPort + ".");

			while (true) {
				Socket clientSocket = listenSocket.accept();
				new Connection(clientSocket);
			}
		} catch (IOException e) {
			System.out.println("Listen socket:" + e.getMessage());
		} finally {
			if (listenSocket != null)
				try {
					listenSocket.close();
					System.out.println("Servidor: liberando porta TCP/7896.");
				} catch (IOException e) {
					/* close falhou */
				}
		}
	}
}

class Connection extends Thread {
	DataInputStream in;
	DataOutputStream out;
	Socket clientSocket;

	public Connection(Socket aClientSocket) {
		try {
			clientSocket = aClientSocket;
			System.out.println("Client port: " + clientSocket.getPort() + "   address:  " + clientSocket.getInetAddress());
			in = new DataInputStream(clientSocket.getInputStream());
			out = new DataOutputStream(clientSocket.getOutputStream());
			this.start();
		} catch (IOException e) {
			System.out.println("Conexao:" + e.getMessage());
		}
	}

	public void run() {
		try { // servidor de repeticao
			int i = 0;
			while (i < 3) {
				String data = in.readUTF(); // le a linha da entrada
				System.out.println("Recebido: " + data);
				Thread.sleep(1000);
				out.writeUTF(data);
				i++;
			}

		} catch (EOFException e) {
			System.out.println("EOF:" + e.getMessage());
		} catch (IOException e) {
			System.out.println("readline:" + e.getMessage());
		} catch (InterruptedException e) {
			e.printStackTrace();
		} finally {
			try {
				clientSocket.close();
				System.out.println("Servidor: fechando conexao com cliente.");
			} catch (IOException e) {
				/* close falhou */
			}
		}

	}
}
```

### TCPClient.java

```java
import java.net.*;
import java.io.*;

public class TCPClient {
	public static void main(String args[]) {
		// arguments supply message and hostname
		Socket s = null;
		try {
			int serverPort = 7896;
			s = new Socket(args[1], serverPort);
			DataInputStream in = new DataInputStream(s.getInputStream());
			DataOutputStream out = new DataOutputStream(s.getOutputStream());
			for (int i = 0; i < 3; i++) {
				out.writeUTF(args[0] + " " + i);
				String data = in.readUTF(); // é uma linha do fluxo de dados
				System.out.println("Recebido: " + data);
			}
		} catch (UnknownHostException e) {
			System.out.println("Socket:" + e.getMessage());
		} catch (EOFException e) {
			System.out.println("EOF:" + e.getMessage());
		} catch (IOException e) {
			System.out.println("readline:" + e.getMessage());
		} finally {
			if (s != null)
				try {
					s.close();
				} catch (IOException e) {
					System.out.println("close:" + e.getMessage());
				}
		}
	}
}
```

### UDPServer.java

```java
import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.SocketException;

public class UDPServer {
	public static void main(String args[]) {
		
		DatagramSocket aSocket = null;
		
		String message;

		try {

			aSocket = new DatagramSocket(6789);

			System.out.println("Servidor: ouvindo porta UDP/6789.");
			byte[] buffer = new byte[1000];

			while (true) {
				DatagramPacket request = new DatagramPacket(buffer, buffer.length);
				aSocket.receive(request);
				message = new String(request.getData()).trim();
				System.out.println("Servidor: recebido \'" + message  + "\'.");
				DatagramPacket reply = new DatagramPacket(request.getData(), request.getLength(), request.getAddress(),
						request.getPort());
				aSocket.send(reply);
			}
		} catch (SocketException e) {
			System.out.println("Socket: " + e.getMessage());
		} catch (IOException e) {
			System.out.println("IO: " + e.getMessage());
		} finally {
			if (aSocket != null)
				aSocket.close();
		}
	}
}
```

### UDPClient.java

```java
import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.net.SocketException;

public class UDPClient {

	public static void main(String args[]) {

		// args fornecem a mensagem e o endereco do servidor.
		DatagramSocket aSocket = null;
		int serverPort = 6789;
		String message;
		
		try {
			aSocket = new DatagramSocket();
			byte[] m = args[0].getBytes();
			InetAddress aHost = InetAddress.getByName(args[1]);
			DatagramPacket request = new DatagramPacket(m, args[0].length(), aHost, serverPort);
			aSocket.send(request);
			
			byte[] buffer = new byte[1000];
			
			DatagramPacket reply = new DatagramPacket(buffer, buffer.length);
			aSocket.receive(reply);
			message = new String(reply.getData()).trim();
			
			System.out.println("Resposta: " + message);
		} catch (SocketException e) {
			System.out.println("Socket: " + e.getMessage());
		} catch (IOException e) {
			System.out.println("IO: " + e.getMessage());
		} finally {
			if (aSocket != null)
				aSocket.close();
		}
	}
}
```

### MulticastPeer.java

```java
import java.net.*;
import java.io.*;

public class MulticastPeer {
	public static void main(String args[]) throws IOException {
		
		// args  prove o conteudo da mensagem e o endereco  do grupo multicast (p. ex. "FF02::1")
		
		int port = 6789;
		MulticastSocket mSocket = null;
		InetAddress groupIp = null;
		InetSocketAddress group = null;
		
		try {
			groupIp = InetAddress.getByName(args[1]);
            group = new InetSocketAddress(groupIp, port);
			
			mSocket = new MulticastSocket(6789);
			mSocket.joinGroup(group, null);
			System.out.println("Entrou do grupo multicast " + args[1]);
			
			byte[] message = args[0].getBytes();
			DatagramPacket messageOut = new DatagramPacket(message, message.length, groupIp, 6789);
			mSocket.send(messageOut);
			byte[] buffer = new byte[1000];
			while (true) {
				DatagramPacket messageIn = new DatagramPacket(buffer, buffer.length);
				mSocket.receive(messageIn);
				System.out.println("Recebido:" + new String(messageIn.getData()).trim());
				buffer = new byte[1000];
			}
		} catch (SocketException e) {
			System.out.println("Socket: " + e.getMessage());
		} catch (IOException e) {
			System.out.println("IO: " + e.getMessage());
		} finally {
			mSocket.leaveGroup(group, null);
			if (mSocket != null)
				mSocket.close();
		}
	}

}
```

---

## Atividade 1: Comunicação TCP Cliente-Servidor

### Análise do Código

**TCPServer.java:**
- Cria um `ServerSocket` na porta 7896
- Aceita conexões de clientes usando `accept()`
- Para cada cliente, cria uma thread (`Connection`)
- Cada conexão processa 3 mensagens do cliente

**TCPClient.java:**
- Conecta ao servidor na porta 7896
- Envia 3 mensagens sequenciais
- Recebe e exibe as respostas do servidor

### Procedimento Experimental

1. **Compilação dos códigos:**
   ```bash
   javac TCPServer.java
   javac TCPClient.java
   ```

2. **Execução do servidor:**
   ```bash
   java TCPServer
   ```
   Saída esperada: `Servidor: ouvindo porta TCP/7896.`

3. **Execução do cliente (em outro terminal):**
   ```bash
   java TCPClient "Olá Servidor" localhost
   ```

4. **Execução simultânea de múltiplos clientes:**
   Abra 3 terminais diferentes e execute clientes simultâneos para testar o comportamento multithread.

### Questões para Análise

1. O que acontece se o servidor não estiver rodando quando o cliente tenta se conectar?
2. Como o servidor gerencia múltiplas conexões simultâneas?
3. Por que há um `Thread.sleep(1000)` no servidor?
4. Qual a função do bloco `finally` em ambos os códigos?

---

## Atividade 2: Comunicação UDP Cliente-Servidor

### Análise do Código

**UDPServer.java:**
- Cria um `DatagramSocket` na porta 6789
- Recebe datagramas usando `receive()`
- Ecoa a mensagem de volta para o remetente

**UDPClient.java:**
- Cria um `DatagramSocket` (porta aleatória)
- Envia um datagrama para o servidor
- Aguarda e exibe a resposta

### Procedimento Experimental

1. **Compilação dos códigos:**
   ```bash
   javac UDPServer.java
   javac UDPClient.java
   ```

2. **Execução do servidor:**
   ```bash
   java UDPServer
   ```
   Saída esperada: `Servidor: ouvindo porta UDP/6789.`

3. **Execução do cliente:**
   ```bash
   java UDPClient "Mensagem UDP" localhost
   ```

4. **Teste de múltiplos clientes:**
   Execute vários clientes simultaneamente e observe o comportamento.

### Questões para Análise

1. Compare o comportamento do UDP com o TCP em termos de conexão.
2. O que acontece se enviarmos múltiplas mensagens rapidamente?
3. Por que não há necessidade de threads no servidor UDP?
4. Qual protocolo é mais adequado para transferência de arquivos grandes?

---

## Atividade 3: Comunicação Multicast

### Análise do Código

**MulticastPeer.java:**
- Cada peer participa do mesmo grupo multicast
- Usa `MulticastSocket` para comunicação
- Envia uma mensagem e escuta todas as mensagens do grupo
- Endereços multicast IPv6: FF02::1 (todos os nós locais)

### Procedimento Experimental

1. **Compilação do código:**
   ```bash
   javac MulticastPeer.java
   ```

2. **Execução de múltiplos peers:**
   
   **Terminal 1:**
   ```bash
   java MulticastPeer "Peer1 conectado" FF02::1
   ```
   
   **Terminal 2:**
   ```bash
   java MulticastPeer "Peer2 conectado" FF02::1
   ```
   
   **Terminal 3:**
   ```bash
   java MulticastPeer "Peer3 conectado" FF02::1
   ```

3. **Observação do comportamento:**
   - Cada peer deve receber mensagens de todos os outros peers
   - Verifique se um peer recebe sua própria mensagem

### Questões para Análise

1. Por que cada peer recebe sua própria mensagem?
2. Qual a vantagem do multicast sobre múltiplas conexões TCP?
3. Como seria implementar um chat usando multicast?
4. Quais são as limitações do multicast em redes WAN?

---

## Atividade 4: Análise Comparativa

### Experimento de Performance

Realize testes comparativos entre TCP e UDP:

1. **Latência:** Meça o tempo de resposta para diferentes tamanhos de mensagem
2. **Throughput:** Compare a taxa de transferência de dados
3. **Confiabilidade:** Simule perda de pacotes e observe o comportamento

### Tabela Comparativa

| Aspecto | TCP | UDP | Multicast |
|---------|-----|-----|-----------|
| Confiabilidade | Alta | Baixa | Baixa |
| Velocidade | Média | Alta | Alta |
| Overhead | Alto | Baixo | Baixo |
| Controle de Fluxo | Sim | Não | Não |
| Detecção de Erros | Sim | Básica | Básica |
| Casos de Uso | Transferências críticas | Streaming, jogos | Distribuição de conteúdo |

---

## Sugestões de Estudo

### Sugestão 1: Chat TCP Multi-usuário
Modifique o servidor TCP para:
- Manter uma lista de clientes conectados
- Retransmitir mensagens para todos os clientes
- Implementar comandos especiais (/quit, /list)

### Sugestão 2: Transferência de Arquivo UDP
Desenvolva um sistema de transferência de arquivos usando UDP:
- Implementar controle de sequência manual
- Adicionar timeout e retransmissão
- Comparar performance com TCP

### Sugestão 3: Sistema de Notificações Multicast
Crie um sistema onde:
- Servidor envia notificações via multicast
- Clientes se inscrevem em diferentes grupos
- Implementar diferentes tipos de mensagem

### Sugestão 4: Monitoramento de Rede
Desenvolva uma aplicação que:
- Monitore tráfego em diferentes protocolos
- Colete métricas de latência e throughput
- Gere relatórios comparativos

---

## Recursos Adicionais

### Bibliografia Recomendada
- COULOURIS, G. et al. Sistemas Distribuídos: Conceitos e Projeto. 5ª ed.
- TANENBAUM, A.; STEEN, M. Sistemas Distribuídos: Princípios e Paradigmas
- STEVENS, W. R. TCP/IP Illustrated, Volume 1

### Ferramentas Úteis
- **Wireshark:** Análise de tráfego de rede
- **netstat:** Verificação de conexões ativas
- **telnet:** Teste de conectividade TCP
- **nmap:** Escaneamento de portas

### Links do Projeto
- [Git Prof. Hugo de Paula](https://github.com/hugodepaula/lab-desenv-aplic-distribuidas/tree/main/aula-redes)
