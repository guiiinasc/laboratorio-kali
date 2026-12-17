# Conclusão

A prática permitiu reproduzir, do início ao fim, um ataque de password spraying contra o
serviço SMB de um ambiente vulnerável (Metasploitable 2), partindo de uma instalação do
Kali Linux e usando o Medusa como ferramenta de auditoria. Todo o exercício foi conduzido
em uma rede isolada host-only (192.168.56.0/24), sem exposição à internet.

## O que foi demonstrado

A enumeração mostrou-se a base do ataque. Antes de testar qualquer senha, o enum4linux
revelou uma lista de usuários válidos do host, o que transforma um ataque às cegas em algo
direcionado: em vez de adivinhar nomes de usuário, já se sabe contra quem disparar.

O password spraying se diferencia da força bruta tradicional. Em vez de testar milhares de
senhas contra uma única conta, o que acionaria bloqueios, o spraying testa poucas senhas
muito comuns contra vários usuários. Na prática costuma ser mais eficaz, porque quase
sempre existe alguém usando uma senha fraca.

A senha padrão foi o ponto mais frágil. A conta msfadmin usava a senha msfadmin, o tipo de
credencial default que o spraying encontra primeiro. O Medusa confirmou o acesso com
"SUCCESS (ADMIN$ - Access Allowed)" e o smbclient validou que a credencial dava acesso real
aos compartilhamentos (tmp, opt, msfadmin, ADMIN$, entre outros).

## Reflexão

O ataque funcionou não por uma falha técnica sofisticada, mas por uma falha de processo:
credenciais padrão nunca trocadas e ausência de política de senhas. Isso reforça que
segurança não é só uma questão de ferramenta, e sim de configuração e higiene de
credenciais. As mesmas técnicas usadas aqui para atacar são as que uma equipe de defesa usa
para auditar o próprio ambiente e corrigir essas fraquezas antes que um atacante real as
explore.

## Medidas de mitigação

- Política de senhas fortes, com comprimento mínimo, complexidade e proibição de senhas
  comuns, removendo as senhas que o spraying testa primeiro.
- Troca de todas as credenciais padrão, eliminando alvos triviais como msfadmin:msfadmin.
- Bloqueio de conta após um número de tentativas, tornando o spraying lento e ruidoso o
  suficiente para ser detectado.
- Autenticação multifator, que barra o acesso mesmo quando a senha correta é descoberta.
- Desativação do SMBv1 e de serviços legados, reduzindo a superfície de ataque (o
  Metasploitable usa Samba 3.0.20, já legado).
- Monitoramento e alertas de autenticações falhas em massa, que permitem identificar o
  spraying em andamento (muitos usuários, mesmas senhas).
- Segmentação de rede e princípio do menor privilégio, limitando o que uma conta
  comprometida consegue alcançar.

## Aprendizados

- Montagem de um laboratório seguro com duas VMs em rede isolada no VirtualBox.
- Uso do Kali Linux e do Medusa para auditoria de autenticação em ambiente controlado.
- Diferença prática entre força bruta e password spraying.
- Importância da enumeração prévia para aumentar a eficácia do teste.
- Capacidade de propor mitigações concretas a partir das vulnerabilidades encontradas.

Todo o conteúdo foi produzido em um ambiente próprio e isolado, com fins exclusivamente
educacionais. Executar estas técnicas contra sistemas de terceiros, sem autorização formal,
é crime.
