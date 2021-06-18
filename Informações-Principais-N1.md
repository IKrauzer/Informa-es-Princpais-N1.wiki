---
# Check list processos internet
---
### 1.0 SEM ACESSO GERAL
1. Validou se é rompimento?
1. Validou se cliente não está bloqueado?
1. Validou se é todos dispositivos ou só um/alguns?
1. Credencial do Cliente está ativa? Está conectada?
1. Efetuado ping dentro do nosso equipamento?
1. Se site específico, efetuado ping e tracert para esse site? Qual site?
1. Testado diretamente em nosso equipamento?
1. Se Huawei, criado WiFi de Teste para validação?
1. Cliente possui DMZ/Redir de Portas?
1. Validado equipamento e link do cliente? Temperatura, sinal da fibra?
1. Equipamento reiniciado?
---
### 1.1 SEM ACESSO CABO
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Equipamentos do cliente passam por algum outro equipamento de rede antes de chegar na ONT?
1. Testou direto na ONT?
1. Validou internet funcionando pelo WiFi (Huawei)?
1. Equipamento reiniciado?
---
### 1.2 SEM ACESSO WIFI
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Validou uptime do equipamento?
1. Se Huawei, efetuado site survey na ONT?
1. Se Huawei, criado WiFi de teste para validar conexão?
1. Sem acesso a todos ou apenas um/alguns dispositivos?
1. Equipamento reiniciado?
---
### 1.3 SEM ACESSO/LENTIDÃO SITE ESPECÍFICO
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Cliente é CGNAT, DNAT, IP Fixo ou Público Dinâmico?
1. Testou com outra credencial em protocolo diferente (Se CGNAT, testar com IP Fixo ou Público Dinâmico / Se IP Fixo ou Público dinâmico, testar com CGNAT / Se DNAT, testar com um dos outros)?
1. Um dispositovo que não acesso ou está lento, ou é em todos?
1. Efetuado ping e tracert do equipamento do cliente e da nossa ONT?
1. Testado em outro link de internet? 4G, ou outro provedor?
1. Equipamento reiniciado?
---
### 2.0 LENTIDÃO GERAL
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Cliente possui DMZ/Redir de Portas?
1. É em um dispositivo ou todos do cliente?
1. Se cabo, testado diretamente em nosso equipamento?
1. Se WiFi, equipmaneto é nosso? Se Huawei, testado com uma rede de testes?
1. Se em um dispositivo, testado com outro?
1. Equipamento reiniciado?
---
### 2.1 LENTIDÃO CABO
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. Cliente possui DMZ/Redir de Portas?
1. Equipamento direto em nossa ONT ou passa por uma rede interna?
1. Testado com outro equipamento?
1. Testado direto na ONT isolando rede interna?
1. Equipamento reiniciado?
---
### 2.2 LENTIDÃO WIFI
1. Validou equipamento e link do cliente? Temperatura, sinal da fibra?
1. WiFi é de um equipamento do cliente ou é de um equipamento nosso?
1. Validou uptime do equipamento?
1. Se Huawei, efetuado site survey na ONT?
1. Se Huawei, criado WiFi de teste para validar conexão?
1. Sem acesso a todos ou apenas um/alguns dispositivos?
1. Equipamento reiniciado?
---
### 3.0 INSTABILIDADE/QUEDAS GERAL
1. Validado equipamento e link do cliente? Temperatura e sinal da fibra?
1. Validado accounting da credencial do cliente?
1. Efetuado ping e tracert do equipamento do cliente e da nossa ONT?
1. Recriado interface WAN da conexão do cliente?
1. Se Parks, efetuado erase/reset na ONT?
1. Equipamento reiniciado?
---
### 3.1 NÃO RECEBE VELOCIDADE CONTRATADA
1. Validado equipamento e link do cliente? Temperatura e sinal da fibra?
1. Valiado velocidade correta na credencial do cliente via ASR1002?
1. Efetuado teste com um computador cabeado direto em nossa ONT isolando a rede interna do cliente?
1. Dispositivo do cliente fast ou giga?
1. Se não possui dispositivos cabeados, instruído cliente referente as tecnologias wireless?
1. Reiniciado equipamento?
---
# Links Úteis:
---
### 4.0 Erros E1 Khomp
``http://www.bemmelhor.com.br/info/index.php?title=Erros_Khomp``
### 4.1 Manual E1 Khomp
``https://fccid.io/ANATEL/02497-15-03237/Manual_do_UMG_100/1A476A43-40ED-4625-8D5C-A043C780E2E8/PDF``
### 4.2 Códigos de Sinalização SIP
``https://www.inforsolutions.com.br/ticket_sol/knowledgebase.php?article=2``
### 4.3 Vericar fabricante pelo MACADDRESS
``https://macvendors.com/``
### 4.4 Verificar portabilidade de linhas no Brasil
``https://consultanumero.abrtelecom.com.br/consultanumero/consulta/consultaSituacaoAtualCtg``
### 4.5 Calculadora IP
``https://ferramentas.lymas.com.br/ipcalc/``
### 4.6 Teste de portas para redirecionamento
``https://testeportas.com.br/``
### 4.7 Conversor de Áudio (Usado para subir áudios no IPBX)
``https://online-audio-converter.com/pt/``
---
# Senhas de acesso padrão
---
### 5.0 Huawei via Web (Acesso admin)
| Usuário | Senha |
| ------- | ----- |
| telecomadmin | admintelecom |
| Epadmin | adminEp |

### 5.1 Huawei via Web (Acesso user)
| Usuário | Senha |
| ------- | ----- |
| root    | admin |
| root    | admin321 |
| root    | admin123 |
| Epuser  | userEp |

### 5.2 Huawei via Putty
| Usuário | Senha |
| ------- | ----- |
| root    | admin |
| root    | adminHW |

---

### 6.0 Parks
| Usuário | Senha |
| ------- | ----- |
| admin   | parks |
| suporte | i360-pswd |

---

### 7.0 ATA Khomp
| Usuário | Senha |
| ------- | ----- |
| admin   | admin |
| admin   | i360-pswd |

### 7.1 E1 Khomp
| Usuário | Senha |
| ------- | ----- |
| admin   | khomp |
| admin   | i360-pswd |

### 7.2 ATA Intelbras
| Usuário | Senha |
| ------- | ----- |
| admin   | admin |
| admin   | i360-pswd |

### 7.3 ATA Grandstream normal (não tem usuário)
| Usuário | Senha |
| ------- | ----- |
| admin   | i360-pswd |

### 7.4 ATA Grandstream 24 ou 32 portas
| Usuário | Senha |
| ------- | ----- |
| admin   | admin |
| admin   | i360-pswd |

---

## Acesso IPBX via web
Usuário: admin				Senha: i360-pswd

****************************

## Acesso IPBX via Putty
Usuário: root				Senha: i360-pswd

****************************

## Acesso Telefone IP Khomp
Usuário: root				Senha: root
Usuário: root				Senha: i360-pswd

****************************

## Acesso Telefone IP Intelbras
Usuário: admin				Senha: admin
Usuário: admin				Senha: i360-pswd

--------------------------------------------------------------------------------------------------

Comandos Huawei (quando acessando via Putty):

## Mostra o MACADDRESS dos dispositivos conectados por cabo na Huawei
display macaddress

## Efetua ping dentro da ONU Huawei
ping <DESTINO>
## Exemplo
ping uol.com.br
## ou
ping 8.8.8.8

--------------------------------------------------------------------------------------------------

Comandos parks:

## Mostrar as configurações
show running-config 

## Mostrar aparelhos conectados
show arp

## Mostrar se há um cabo conectado na lan 1 ou 2 (substitua o "x" pelo número da porta)
show interface giga-ethernet0/0/x

## Mostra o SERIAL do Parks
show inventory

## Mostra o tempo que a ONU está ligada
show uptime

## Mostra a versão do Parks
show version

## Mostra as linhas registradas
show sip-ua register status

## Mostra ligações em andamento
show sip dialogs

## Mostra sinal dBm
show gpon power-level

#####################################################
## Linha Muda apenas de um lado na Parks, rodar comandos abaixo (Pode copiar todas as 9 linhas do script abaixo e colar direto na ONT)

conf t

ip route default 10.130.3.1 voip

no ip route 172.16.0.0/12 10.140.0.254

interface virtual-ethernet0/0/0.69
 ip address dhcp
 no multicast
 no shutdown

end

copy r s

#####################################################

## Mais comandos Parks disponíveis no site
https://atendimentoparks.freshdesk.com/support/login

E-mail: supote@onetelecom.net.br
Senha: 12345678

--------------------------------------------------------------------------------------------------

## REDIRECIONAMENTO DE PORTAS PARKS

config terminal
!
nat-rule REDIR tcp any any eq 10619 change-destination-to 192.168.1.74 port 8080
nat-rule REDIR tcp any any eq ***** change-destination-to ***.***.*.* port *****
!
interface pppoe1
ip nat REDIR in
!
end
!
copy running-config startup-config

--------------------------------------------------------------------------------------------------

## Parks, shopping outlet NH - problema de telefone. 

## efetuar reload

## user: brgroup
## senha: @tca123

## Digitar comando abaixo e na pergunta digita N
reload

--------------------------------------------------------------------------------------------------

## Parks ivoti

## user: brgroup
## password:


--------------------------------------------------------------------------------------------------

## CONFIGURAR DMZ EM Parks

conf t
!
nat-rule DMZ ip any any change-destination-to 10.1.1.56
!
interface pppoe1
ip nat DMZ in
!
end
!
copy r s 

--------------------------------------------------------------------------------------------------

## Perguntas que devem ser respondidas para LENTIDÃO:

# Horário?
# Quais dispositivos apresentam lentidão?
# É somente em um site ou em todos?
# Quantos computadores e/ou dispositivos estão conectados no momento?
# É só em um computador ou em todos?

	# Cliente tem roteador WiFi?
	#    Se Sim:
		# Verificar se lentidão é só na rede WiFi
		# Efetuar testes via cabo direto na ONU, após verificar Taxa de Download e Upload;
	#    Se Não:
		# Efetuar testes via cabo direto na ONU, após verificar Taxa de Download e Upload; Qual a
		# banda contratada? Nível de sinal na ONU IP da ONU? Quanto tempo estava autenticado?


## Perguntas que devem ser respondidas para SEM ACESSO:

# Desde qual horário?
# Se é Parks: LED GPON aceso, apagado ou piscando?
# Se é Huawei: LED LOSS aceso, piscando ou vermelho?

	# ONU está acessível?
	#    Se sim, qual o nível de sinal?
		# Se há algum outro equipamento desligado (router do cliente, hub ou switch)?
		# Se ONU autentica e desautentica com frequência?
		
	#    Se não:
		# Verificar se o conector da ONU não está quebrado e/ou desconectado
		# Se há algum cabo rompido na estrutura interna/externa do cliente
		# IP da ONU

--------------------------------------------------------------------------------------------------

### Comandos OLT Huawei - Verificar se online / Verificar IP / Verificar sinal ###

%%%%%%%%
## Verificar equipamento
## Acessar OLT, digitar o comando:
enable

## Após digitar um dos comandos abaixo:

display ont info by-sn <SERIAL> 
## Pesquisa a ONT do cliente pelo Serial

display ont info by-desc <DESCRIPTION>
## Pesquisa a ONT pela descrição, (Nome_Sobrenome_Contrato / exemplo: William_Mendes_50146946)

## Se esses comandos não mostrar o serial significa duas coisas: ONT é Bridge (Validar modelo) ou ela está resetada.
%%%%%%%%

%%%%%%%%
## Verificar sinal
## Acessar OLT, digitar o comando:
enable

## Digitar o comando abaixo:
config

## Acessar interface onde está o equipamento do cliente com o comando abaixo:
interface gpon X/x
## Exemplo: interface gpon 0/1

## Após digitar um dos comandos abaixo:

display ont optical-info <PON> <ID>
## Pesquisa o sinal pelo ID específico do cliente

display ont optical-info <PON> all
## Pesquisa o sinal de todas as ONT's dessa PON

display ont info <PON> <ID>
## Mesma informação do comando "display ont info by-sn <SERIAL>"

display ont info <PON> all
## Pesquisa as informações de todas as ONT's da PON (Serial / Se está online / Descrição delas)
%%%%%%%%

--------------------------------------------------------------------------------------------------

### Comandos OLT Parks - Verificar IP - Sinal - Profile ###

## Acessar OLT e digitar um dos comandos abaixo:

show gpon onu <SERIAL> summary
## Mostra sinal, IP e versão da ONT

show gpon onu <SERIAL>
## Mostra profile e as VLAN's em cada porta LAN da ONT.

--------------------------------------------------------------------------------------------------

### Comandos Cisco ASR1002 - Gerenciados de PPPOE na VLAN_52 (CGNAT, IP Fixo e Público Dinâmico)

## Acessar o ASR1002 e digitar o comando abaixo:

show subscriber session username <PPPOE>
## Mostra se está online, o uptime, o IP (Se CGNAT ou IP Fixo) e a velocidade que está na credencial