# Relatório Executivo — TCC: Autenticação e Autorização em APIs RESTful (crAPI)

**Autor:** Vinicius Lima
**Alvo:** crAPI (OWASP), aplicação deliberadamente vulnerável para treinamento,
executada localmente em Docker, em rede interna isolada entre duas VMs
(Ubuntu Server e Kali Linux). Nenhum sistema real foi testado.
**Método:** PTES, abordagem gray-box, testes manuais com Burp Suite, Postman,
ffuf e Crunch, com contas de teste próprias.
**Ambiente do estudo:** [fork da crAPI ajustado para o trabalho](https://github.com/ViniciusH97/crAPI)

## Resumo

O trabalho validou, com exploração prática, as duas classes de falha mais
críticas do OWASP API Security Top 10 2023: **BOLA (API1)** e **Broken
Authentication (API2)**. Com uma conta comum autenticada foi possível ler
dados de outros usuários alterando identificadores de objeto; sem nenhuma
conta, foi possível tomar contas alheias por força bruta no OTP de
redefinição de senha, contornando a proteção da versão atual da API pela
versão legada ainda ativa.

Foram **5 achados validados** e **3 hipóteses não validadas**, declaradas
como limitação ao final. A severidade abaixo é qualitativa e relativa a uma
API de produção equivalente: como o alvo é uma aplicação de treinamento
vulnerável por design, não foi atribuído CVSS numérico.

## Achados validados

| ID | Achado | OWASP | CWE | Severidade | Status |
|---|---|---|---|---|---|
| F-01 | BOLA no relatório de mecânico (`report_id`) | API1:2023 | CWE-863 | Alta | Validado |
| F-02 | BOLA na localização de veículo (`vehicleId`) | API1:2023 | CWE-863 | Alta | Validado |
| F-03 | Força bruta no OTP via versão legada da API | API2:2023 | CWE-307 | Crítica | Validado |
| F-04 | Enumeração de usuários no login | API2:2023 | CWE-204 | Média | Validado |
| F-05 | Exposição excessiva de dados na comunidade | API3:2023 | CWE-359 | Média | Validado |

### F-01 — BOLA no relatório de mecânico

- **Endpoint:** `GET /workshop/api/mechanic/mechanic_report?report_id={id}`
- **Evidência:** autenticado como usuário comum, alterar o `report_id`
  sequencial retornou o relatório de outro usuário: e-mail, telefone, VIN e
  dados do mecânico. Detalhamento em
  [5 - Exploitation](5%20-%20Exploitation/README.md).
- **Impacto:** leitura de dados pessoais de qualquer usuário enumerando IDs
  sequenciais, sem nenhuma barreira além de ter uma conta.
- **Mitigação:** validar no servidor se o usuário do JWT é o dono do recurso
  em todo endpoint que recebe ID de objeto, retornando 403/404 caso não seja.
  UUID no lugar de ID sequencial é defesa em profundidade, não substitui a
  checagem de propriedade.

### F-02 — BOLA na localização de veículo

- **Endpoint:** `GET /identity/api/v2/vehicle/{vehicleId}/location`
- **Evidência:** usando o `vehicleId` de outro usuário, obtido na resposta da
  comunidade (F-05), a API retornou coordenadas, nome completo e e-mail do
  proprietário.
- **Impacto:** rastreamento de localização de terceiros — o dado mais
  sensível exposto no estudo.
- **Mitigação:** mesma checagem de propriedade do F-01, aplicada também a
  objetos referenciados por UUID: identificador difícil de adivinhar não é
  controle de acesso.

### F-03 — Força bruta no OTP via versão legada

- **Endpoints:** `POST /identity/api/auth/v3/check-otp` (com proteção) e
  `POST /identity/api/auth/v2/check-otp` (legado, sem a mesma proteção)
- **Evidência:** o OTP tem 4 dígitos (10.000 combinações). Na v3, as
  tentativas foram barradas; trocando a versão no caminho para v2, a força
  bruta com Burp Intruder e depois ffuf/Crunch encontrou o código, redefiniu
  a senha e permitiu login completo na conta da vítima. Duas contas de teste
  foram comprometidas.
- **Impacto:** tomada de conta sem conhecer a senha, bastando saber o e-mail.
  Sem notificação de troca de senha, o acesso persiste até o dono perceber.
- **Mitigação:** rate limiting e bloqueio progressivo por conta/IP também nas
  versões antigas — ou, melhor, **remover versões legadas da API**; OTP com
  mais entropia e validade curta; notificação de troca de senha; MFA com
  TOTP. Inventário de versões é parte da correção (OWASP API9:2023).

### F-04 — Enumeração de usuários no login

- **Endpoint:** `POST /identity/api/auth/login`
- **Evidência:** e-mail cadastrado com senha errada retorna
  `Invalid Credentials`; e-mail não cadastrado retorna
  `Given a E-mail is not registered`. A diferença revela quais e-mails têm
  conta.
- **Impacto:** facilita ataques direcionados (força bruta, phishing, F-03)
  ao confirmar alvos válidos.
- **Mitigação:** mensagem genérica única para qualquer falha de login, com
  tempo de resposta consistente, e rate limiting no endpoint.

### F-05 — Exposição excessiva de dados na comunidade

- **Endpoint:** `GET /community/api/v2/community/posts`
- **Evidência:** a listagem de posts retorna, de cada autor, nickname, e-mail
  e `vehicleId` — mais do que a tela precisa exibir. Foi essa resposta que
  forneceu o identificador usado no F-02.
- **Impacto:** coleta em massa de e-mails e identificadores que alimentam os
  demais ataques.
- **Mitigação:** retornar só as propriedades necessárias à funcionalidade
  (autorização em nível de propriedade, API3:2023) e nunca identificadores
  internos de outros objetos.

## Observações e hipóteses não validadas

Declaradas para não inflar o resultado:

- **BFLA (API5:2023):** endpoints administrativos foram mapeados, mas a
  exploração com usuário comum **não foi validada** neste trabalho.
- **JWT:** o token observado usa RS256 e validade de 7 dias (`exp - iat`).
  Assinatura inválida no jwt.io sem a chave pública é esperado e **não** é
  achado. Validação de assinatura/algoritmo pelo servidor, logout e
  revogação não foram testados; validade longa é ponto de atenção para
  estudo futuro.
- **Nikto:** apontamentos genéricos da ferramenta não foram validados
  manualmente e não entraram como achados.

## Limitações de reprodutibilidade

- A versão/commit exato da crAPI testada e as datas dos testes não foram
  registrados nas etapas; o fork usado está linkado acima.
- As evidências são capturas de tela nas etapas; requisições/respostas
  sanitizadas em texto facilitariam a reprodução por terceiros.
- Conclusões valem para o laboratório: impacto em produção (LGPD, escala,
  disponibilidade) é extrapolação qualitativa, não medição.

## Conclusão

Os testes mostram que autenticação válida não é autorização: sem checagem de
propriedade em cada objeto, qualquer usuário lê dados dos demais; e sem
inventário e remoção de versões legadas, a proteção da versão atual é
contornável pela antiga. As correções prioritárias são checagem de
propriedade no servidor, remoção da v2 do `check-otp` com rate limiting,
respostas genéricas de login e minimização de dados nas respostas — com
testes automatizados de BOLA no pipeline para a falha não voltar.

## Etapas do trabalho (PTES)

1. [Pre-engagement Interactions](1%20-%20Pre-engagement%20interections/README.md)
2. [Intelligence Gathering](2%20-%20Intelligence%20Gathering/README.md)
3. [Threat Modeling](3%20-%20Threat%20Modeling/README.md)
4. [Vulnerability Analysis](4%20-%20Vulnerability%20Analysis/README.md)
5. [Exploitation](5%20-%20Exploitation/README.md)
6. [Post Exploitation](6%20-%20Post%20Exploitation/README.md)
7. Reporting — este documento
