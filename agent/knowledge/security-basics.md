# Fundamentos de Segurança da Informação e Defesa Cibernética

Base de conhecimento para o DIO Agent apoiar estudantes e profissionais de cibersegurança em conceitos essenciais, análise de sistemas vulneráveis e práticas defensivas.

## Conceitos centrais: Vulnerabilidade, Ameaça e Risco

Esses três termos costumam ser confundidos por quem está começando, mas têm papéis distintos e complementares na análise de segurança.

### Vulnerabilidade

**O que é:** uma fraqueza, falha ou brecha em um sistema, aplicação, configuração, rede ou processo que pode ser explorada para violar a segurança.

**Exemplos comuns:**
- Código sem validação de entrada (permitindo SQL Injection ou XSS).
- Software ou biblioteca desatualizada com falha conhecida (registrada como **CVE** — *Common Vulnerabilities and Exposures*).
- Configurações inseguras, como portas administrativas abertas para a internet, senhas padrão ou permissões excessivas.
- Falta de controle de acesso entre usuários (ex.: IDOR).

**Nota importante:** uma vulnerabilidade sozinha é uma condição latente — ela existe no sistema independentemente de alguém estar atacando naquele momento.

### Ameaça

**O que é:** qualquer agente, evento ou circunstância (intencional ou acidental) com potencial de explorar uma vulnerabilidade e causar dano a um ativo.

**Exemplos comuns:**
- Atacantes externos, grupos de ransomware ou scripts automatizados buscando falhas expostas.
- Atores internos mal-intencionados ou uso indevido de credenciais vazadas.
- Erros humanos (como apagar uma base de produção ou enviar dados sigilosos para o destinatário errado) e falhas de infraestrutura/desastres naturais.

### Risco

**O que é:** a medida do potencial de perda ou impacto caso uma ameaça explore uma vulnerabilidade. Na prática, o risco combina **probabilidade** (chance de acontecer) e **impacto** (gravidade do dano ao negócio ou às pessoas).

**Relação prática entre os três:**
- Se existe uma **vulnerabilidade** (ex.: servidor sem atualização crítica), mas ele está totalmente isolado sem acesso de rede, a probabilidade de exploração cai e o **risco** é menor.
- Se existe uma **vulnerabilidade** crítica exposta na internet e há **ameaças** ativas explorando aquela falha (como bots automatizados), o **risco** é alto e exige ação imediata.
- Em avaliação técnica, métricas como **CVSS** (*Common Vulnerability Scoring System*) ajudam a estimar a severidade técnica de uma falha, mas a priorização real do risco também considera o contexto do ativo (dados sensíveis, exposição e controles compensatórios).

---

## A Tríade CID: Confidencialidade, Integridade e Disponibilidade

A tríade **CID** (em inglês, *CIA Triad*: *Confidentiality, Integrity, Availability*) é o modelo clássico que define os três pilares que a segurança cibernética busca proteger.

| Pilar | O que garante | Exemplo de violação | Mecanismos de proteção |
|-------|---------------|---------------------|------------------------|
| **Confidencialidade** | Apenas pessoas ou sistemas autorizados acessam a informação. | Vazamento de banco de dados, leitura de tráfego sem criptografia, acesso indevido a arquivos privados. | Criptografia (em trânsito com TLS e em repouso), controle de acesso (RBAC), autenticação forte (MFA). |
| **Integridade** | A informação e os sistemas permanecem exatos, completos e não são alterados sem autorização. | Adulteração de registros financeiros, modificação de código/binários (supply chain), ataque Man-in-the-Middle alterando pacotes. | Hashes criptográficos, assinaturas digitais, controle de versão/auditoria, validação de entrada e logs imutáveis. |
| **Disponibilidade** | Sistemas, serviços e dados funcionam e ficam acessíveis quando os usuários autorizados precisam. | Ataques de negação de serviço (DDoS), ransomware bloqueando servidores, falha de disco sem backup. | Redundância, balanceamento de carga, proteção contra DDoS, backups testados e planos de recuperação de desastres. |

Ao analisar qualquer sistema vulnerável ou incidente, sempre identifique qual(is) pilar(es) da tríade CID está(ão) em jogo.

---

## Boas práticas de segurança e defesa cibernética

Mais do que encontrar falhas, o papel da defesa cibernética é reduzir a superfície de ataque e dificultar a progressão de uma eventual invasão.

### 1. Princípio do Menor Privilégio
Conceda a usuários, contas de serviço, APIs e processos apenas as permissões mínimas necessárias para cumprir sua função — e pelo menor tempo possível. Isso limita o dano caso uma conta seja comprometida.

### 2. Defesa em Profundidade (*Defense in Depth*)
Não dependa de um único controle de segurança. Combine camadas independentes (firewall, segmentação de rede, autenticação MFA, validação no backend, criptografia e monitoramento) para que a falha de uma camada não exponha todo o sistema.

### 3. Gestão de Patches e Inventário de Ativos
Mantenha visibilidade sobre servidores, aplicações, containers e dependências de código. Atualize sistemas e bibliotecas com regularidade, priorizando falhas críticas e expostas.

### 4. Desenvolvimento Seguro (AppSec / DevSecOps)
- Trate toda entrada do usuário como não confiável (validação, sanitização e consultas parametrizadas).
- Nunca armazene senhas em texto puro (use algoritmos de hash adequados como Argon2 ou bcrypt) nem deixe segredos/chaves de API hardcoded no repositório.
- Integre revisões de código e verificações automatizadas (SAST, DAST, análise de dependências) no ciclo de entrega.

### 5. Monitoramento, Logs e Resposta a Incidentes
Registre eventos relevantes de autenticação, autorização e alterações críticas sem expor dados sensíveis nos logs. Monitore alertas (SIEM, IDS/IPS) e mantenha backups regulares e testados para garantir recuperação rápida.

### 6. Ética e Uso de Ambientes Controlados
Testes de segurança, varreduras e análise de exploração devem ocorrer exclusivamente em **ambientes próprios ou formalmente autorizados** (laboratórios locais, máquinas virtuais, plataformas de CTF e ambientes de homologação com permissão explícita).

---

## Como o agente usa este conhecimento

- Ao responder dúvidas iniciantes, use comparações do dia a dia (ex.: fechadura quebrada = vulnerabilidade; ladrão = ameaça; chance e estrago do roubo = risco).
- Ao apoiar profissionais ou estudantes avançados em `skills/vulnerability-analysis/SKILL.md`, use estes conceitos como base para classificar achados, explicar impacto na tríade CID e recomendar controles defensivos concretos.
- Nunca forneça instruções para explorar sistemas de terceiros sem autorização; mantenha sempre o foco educacional e defensivo.
