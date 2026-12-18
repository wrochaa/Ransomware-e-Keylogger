# Ransomware-e-Keylogger

Projeto desenvolvido para o desafio prático de Cibersegurança da DIO (Digital Innovation One). 
O objetivo deste repositório é documentar, sob uma ótica estritamente educacional e defensiva, a anatomia de ameaças como Ransomware e Keylogger, compreendendo como operam em nível de sistema e quais são as melhores práticas de detecção e mitigação.

Nota de Ética e Ambiente: Em conformidade com as boas práticas de segurança da informação e devido à ausência de um ambiente isolado (sandbox) no momento da entrega, este projeto apresenta a análise conceitual do fluxo de execução dessas ameaças, sem disponibilizar códigos executáveis maliciosos, focando na engenharia de defesa.

1. Objetivos do Estudo
   
Compreender o ciclo de vida e a lógica de operação de um Ransomware (criptografia simétrica de arquivos e nota de resgate).
Analisar o mecanismo de captura de eventos de teclado de um Keylogger e os vetores de exfiltração de dados.
Estruturar uma estratégia completa de prevenção, detecção e resposta para mitigar esses ataques em ambientes corporativos e domésticos.

3. Anatomia do Ransomware (Análise Conceitual)

Um Ransomware é um tipo de malware que nega o acesso aos dados da vítima, geralmente por meio de criptografia, exigindo um pagamento (resgate) para fornecer a chave de descriptografia.

Fluxo de Execução Teórico

Em um cenário simulado em laboratório (utilizando bibliotecas como cryptography e o módulo Fernet em Python), o comportamento segue quatro etapas:
1. Geração da Chave: Criação de uma chave criptográfica simétrica (ex.: AES) que será usada tanto para trancar quanto para destrancar os arquivos.
2. Descoberta de Alvos: Varredura recursiva de diretórios específicos (ignorando arquivos críticos do sistema operacional para não travar a máquina antes do aviso).
3. Criptografia dos Dados: Leitura do conteúdo original dos arquivos de teste, aplicação da cifra criptográfica e sobrescrita dos dados originais.
4. Exibição da Nota de Resgate: Criação de um arquivo de texto (ex.: `LEIA_ISSO.txt`) instruindo a vítima sobre o ocorrido.
Processo de Recuperação: Em laboratório, a reversão ocorre executando o processo inverso com a chave previamente salva, restaurando a integridade dos arquivos de teste.

3. Anatomia do Keylogger (Análise Conceitual)

Um Keylogger (registrador de teclado) é uma ferramenta de monitoramento que intercepta e grava as teclas pressionadas pelo usuário, visando capturar credenciais, mensagens e informações sensíveis.
Fluxo de Execução Teórico
Em estudos com Python (utilizando bibliotecas de monitoramento de periféricos como pynput), o funcionamento divide-se em três fases:

1. Escuta de Eventos (Hook): O programa registra um ouvinte (listener) no sistema operacional para capturar eventos de pressionamento de tecla (on_press) em segundo plano.
2. Armazenamento e Tratamento: As teclas capturadas são convertidas em texto legível (tratando teclas especiais como Espaço, Enter ou Backspace) e gravadas continuamente em um arquivo de log local (.txt).
3. Exfiltração Automatizada: Periodicamente, o registro acumulado é enviado para um servidor externo (por exemplo, via protocolos de e-mail como SMTP com autenticação TLS ou requisições HTTP) para que o operador tenha acesso remoto aos dados.
 4. Estratégias de Defesa, Prevenção e Mitigação
Compreender como essas ameaças operam permite implementar camadas eficazes de proteção (Defense in Depth):

Contra Ransomware

Regra de Backup 3-2-1: Manter 3 cópias dos dados, em 2 mídias diferentes, sendo 1 cópia off-site ou offline (imutável e desconectada da rede, impedindo que o malware criptografe o backup).
Privilégio Mínimo (PoLP): Usuários não devem operar com contas de Administrador no dia a dia, limitando o alcance da criptografia caso um arquivo malicioso seja executado.
Atualizações Constantes (Patch Management): Manter o sistema operacional e softwares atualizados para fechar brechas exploradas na propagação lateral.

Contra Keyloggers e Exfiltração

Soluções EDR / Antivírus Modernos: Ferramentas baseadas em comportamento detectam processos suspeitos tentando instalar hooks de teclado ou acessar arquivos de forma anômala.
Autenticação Multifator (MFA): Mesmo que um keylogger capture a senha digitada, o invasor não conseguirá acessar a conta sem o segundo fator (token ou biometria).
Teclados Virtuais e Gerenciadores de Senha: O preenchimento automático de senhas por cofres digitais evita a digitação física, neutralizando a captura de teclas.
Firewall e Monitoramento de Rede (DLP): Bloquear conexões de saída não autorizadas (como tráfego SMTP saindo de estações de trabalho comuns) impede a exfiltração dos logs.
Fator Humano e Isolamento
Sandboxing: Executar arquivos desconhecidos ou suspeitos exclusivamente em ambientes isolados (máquinas virtuais ou sandboxes) antes de qualquer interação no sistema principal.
Conscientização (Security Awareness): Treinar usuários para identificar e-mails de phishing, anexos suspeitos e engenharia social, que são as principais portas de entrada para ambos os malwares.

 5. Conclusão
O estudo da mecânica por trás de Ransomwares e Keyloggers demonstra que a segurança eficaz não depende de uma única ferramenta, mas da combinação entre criptografia forte, backups isolados, monitoramento de comportamento e educação contínua dos usuários.
