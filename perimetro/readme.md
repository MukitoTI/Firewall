# Firewall Perimetro

<img width="1065" height="600" alt="image" src="https://github.com/user-attachments/assets/d73e1f68-f636-4395-9912-e7fb42f29e5c" />

Um firewall de perímetro funciona como um filtro entre a rede interna de uma empresa e as redes externas não confiáveis, como a Internet. 
Ele examina todos os pacotes de entrada e saída da rede e os permite ou bloqueia com base em regras de segurança preestabelecidas. 
Em geral, o firewall de perímetro toma essa decisão examinando os cabeçalhos dos pacotes, que incluem endereços IP de origem e destino, números de porta e tipos de protocolo.

Em uma configuração corporativa, um firewall de perímetro geralmente usa algoritmos complexos para analisar o estado das conexões ativas. 
Ele usa a inspeção com estado para rastrear o estado das conexões de rede - como se são novas, estabelecidas ou relacionadas a 
conexões existentes - e toma as decisões de acesso de acordo. Esse método garante que os pacotes de entrada façam parte de uma conversa em andamento, 
em vez de tentativas não solicitadas de acesso à rede.

Os firewalls de perímetro modernos também podem realizar inspeções mais profundas, incluindo o exame da carga útil dos pacotes em busca de ameaças ou anomalias conhecidas. 
A inspeção profunda de pacotes (DPI) é fundamental para identificar e atenuar ameaças cibernéticas sofisticadas que, de outra forma, 
poderiam contornar as verificações básicas de segurança.

# Tipos de firewalls de perímetro

Firewall de filtragem de pacotes

<img width="1128" height="511" alt="image" src="https://github.com/user-attachments/assets/ee8e0e91-976a-42dc-b34b-e318e0fdc88e" />

Os firewalls de filtragem de pacotes funcionam na camada de rede e gerenciam a movimentação de pacotes de dados entre as redes. 
Esses dispositivos aplicam um conjunto de critérios predefinidos que examinam as características dos pacotes, 
como os endereços IP de origem e destino, as portas em uso e os protocolos de comunicação. 
Quando os atributos de um pacote estão em conformidade com essas regras, o firewall concede a passagem; caso contrário, o firewall nega a entrada.

---

Firewall de inspeção de estado

<img width="1117" height="557" alt="image" src="https://github.com/user-attachments/assets/183f2230-70c1-404c-8d64-cb324b1ee3bc" />


Os firewalls de inspeção estatística desempenham um papel crucial no monitoramento das conexões ativas da rede. 
Eles examinam o contexto dos pacotes de dados que entram e saem da rede, permitindo apenas pacotes reconhecidamente seguros. 
Esses firewalls funcionam nas camadas de rede e de transporte (camadas 3 e 4 do modelo OSI (Open Systems Interconnection)), 
concentrando-se na filtragem do tráfego, compreendendo seu estado atual e o contexto dos fluxos de tráfego. 
Essa abordagem de segurança oferece uma defesa mais abrangente do que a simples filtragem de pacotes, pois considera o contexto mais amplo do tráfego da rede.

O principal recurso de um firewall de inspeção stateful é o processo de exame de pacotes. 
Ele verifica meticulosamente os detalhes de cada pacote para ver se estão alinhados com os padrões estabelecidos de conexões seguras. 
Se um pacote corresponder a uma conexão segura conhecida, ele poderá passar; caso contrário, estará sujeito a verificações adicionais para determinar a legitimidade.

---

Firewall proxy

<img width="1064" height="558" alt="image" src="https://github.com/user-attachments/assets/125aec84-2b7a-4d9c-9496-5c99279f1e2b" />

Um proxy firewall serve como uma linha de defesa essencial na camada de aplicativos para a segurança da rede. 
Sua principal função é atuar como intermediário, examinando as mensagens que passam entre os sistemas internos e os servidores externos. 
Esse processo ajuda a proteger os recursos da rede contra possíveis ameaças cibernéticas.

Os firewalls proxy vão além dos recursos dos firewalls padrão, que normalmente não descriptografam nem realizam inspeções detalhadas do tráfego do protocolo de aplicativos. 
Em vez disso, os firewalls proxy realizam exames minuciosos do tráfego de entrada e saída, procurando indicadores de ataques cibernéticos ou infiltração de malware. 
Um aspecto crítico de seu design são os endereços IP, que impedem qualquer contato direto entre as redes externas e a rede interna segura.

Os computadores da rede interna usam o proxy como portal para a Internet. 
Quando um usuário busca acesso a um recurso externo, o firewall proxy captura a solicitação e a avalia de acordo com as diretrizes de segurança estabelecidas. 
Se a solicitação atender aos critérios de segurança, o firewall se conectará ao recurso em nome do usuário, garantindo apenas conexões seguras e permitidas.

---

Firewall de próxima geração (NGFW)

<img width="1092" height="575" alt="image" src="https://github.com/user-attachments/assets/a1464de4-28a9-4660-9b84-2d46b7356bd9" />

Um NGFW, ou firewall de próxima geração, representa um avanço na tecnologia de segurança de rede. 
Ele amplia os recursos de um firewall convencional com estado ao incorporar recursos adicionais. 
Esses recursos normalmente incluem o reconhecimento de aplicativos, que permite que o NGFW detecte e controle o tráfego no nível do aplicativo, 
e sistemas integrados de detecção de intrusão (IDS) e sistemas de prevenção de intrusão (IPS) que funcionam para identificar e bloquear ameaças complexas.

Um NGFW opera aplicando políticas de segurança não apenas nos níveis tradicionais de porta e protocolo, mas também no nível de tráfego de aplicativos. 
Isso permite um controle mais granular sobre os pontos de entrada e saída de uma rede. Usando a percepção no nível do aplicativo, 
um NGFW pode impedir atividades potencialmente perigosas que poderiam contornar as proteções de um firewall padrão.

A funcionalidade do NGFW inclui a incorporação de inteligência de fora da rede para informar suas defesas. 
Essa inteligência de ameaças pode ajudar a identificar ameaças emergentes e melhorar a resposta do firewall a elas. 
Diferentemente dos firewalls tradicionais, os NGFWs melhoram a profundidade e a amplitude da segurança da rede e, ao mesmo tempo, simplificam a administração.



