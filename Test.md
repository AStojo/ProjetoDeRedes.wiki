Projeto Sockets - Grupo 2
Redes de Computadores 2025/2026
_____________________________________________________

CLASSES DO PROJETO
_____________________________________________________

Ficheiro | Descrição

Servidor.java | Arranca o servidor TCP e UDP

Atendente.java | Trata cada cliente ligado

GerirCliente.java | Gere a lista de clientes ativos

Logger.java | Imprime mensagens com hora

Cliente.java | Aplicação do cliente

ThreadRecetora.java | Recebe mensagens do servidor em paralelo

UdpServidorDescoberta.java| Responde a pedidos UDP

UdpClienteDescoberta.java | Descobre o servidor na rede via UDP

______________________________________________________
Como testar a funcionalidade UDP

Iniciar o servidor normalmente
Abrir um novo terminal e correr:

java projetoSockets_Grupo2.UdpClienteDescoberta
Resultado se o servidor estiver ligado:
Servidor encontrado: SERVER 127.0.0.1 5000
Resultado se o servidor não estiver ligado:
Nenhum servidor encontrado na rede.

Como testar o envio de ficheiros

Ligar o cliente ao servidor
Registar um nome (ex: ana)
Escrever o comando <code>SEND teste.txt
O ficheiro aparece na pasta <code>uploads/</code> do servidor

Regras:

Tamanho máximo: 5 MB
Nomes como <code>../../ficheiro.txt</code> são rejeitados automaticamente

Limitações conhecidas

O cliente não suporta ficheiros acima de 5 MB
A descoberta UDP usa broadcast, pode não funcionar em todas as redes
O servidor não guarda histórico de mensagens
Se o cliente fechar sem escrever QUIT, o servidor deteta e remove-o automaticamente