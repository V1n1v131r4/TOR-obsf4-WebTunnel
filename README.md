# TOR + obsf4 e WebTunnel
Instalação e Configuração do obfs4 e WebTunnel no TOR

# Obtenha bridges obfs4 válidas:
Acesse: https://bridges.torproject.org/options

Ou envie um e-mail para bridges@torproject.org (com o corpo: get transport obfs4) 

## Abra o Tor Browser e vá para configuração:
- Inicie o Tor Browser.
- Clique em "Configurar" (Configure).
- Selecione: "Preciso usar uma bridge" (I need to use a bridge).
- Escolha: "obfs4" ou cole uma bridge manualmente. 
- Cole a bridge obtida: Exemplo:
```
Bridge obfs4 192.95.36.142:443 5E9B78D2... cert=QjKm... iat-mode=0
```
Conecte-se. O Tor usará o obfs4 automaticamente. 

# Se quiser usar no sistema (Kali) via torrc:
Instale o obfs4proxy:
```
sudo apt install obfs4proxy
```
Edite o arquivo de configuração:
```
sudo nano /etc/tor/torrc
```
Adicione:
```
UseBridges 1
ClientTransportPlugin obfs4 exec /usr/bin/obfs4proxy
Bridge obfs4 <IP>:<PORT> <FINGERPRINT> cert=<CERT> iat-mode=0
```
Substitua pelos dados reais da bridge obtida. 
Reinicie o Tor:
```
sudo systemctl restart tor
```
Inicie o Tor Browser normalmente. 

# Importante:
Nunca edite torrc sem ter bridges válidas.
O Tor Browser não usa o torrc do sistema por padrão — ele roda com sua própria instância. 
Para usar bridges, a forma mais segura é pela interface do Tor Browser. 
