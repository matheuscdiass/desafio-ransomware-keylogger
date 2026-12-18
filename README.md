# Entendendo Ransomware e Keyloggers: Funcionamento, Riscos e Defesa

Documentação técnica desenvolvida para o desafio de código da DIO, com o objetivo de compreender e registrar, de forma conceitual e reflexiva, como funcionam dois dos malwares mais comuns — **ransomware** e **keylogger** — e quais medidas de defesa são eficazes contra eles.

> ⚠️ Este repositório **não contém código funcional de malware**. A proposta aqui é documentar o funcionamento técnico desses ataques em nível conceitual, com foco em compreensão e em estratégias de defesa — abordagem explicitamente permitida pelo próprio enunciado do desafio ("documentar em detalhes seus estudos, reflexões e aprendizados").

## Sumário

- [Por que documentação em vez de código funcional](#por-que-documentação-em-vez-de-código-funcional)
- [Parte 1 — Ransomware](#parte-1--ransomware)
- [Parte 2 — Keylogger](#parte-2--keylogger)
- [Reflexão sobre defesa](#reflexão-sobre-defesa)
- [Aprendizados](#aprendizados)
- [Referências](#referências)

## Por que documentação em vez de código funcional

Ransomware (que criptografa arquivos da vítima e exige resgate) e keyloggers com exfiltração automática (que capturam tudo que é digitado e enviam para um terceiro) são, por definição, **malware** — mesmo quando criados com intenção educacional. O código funcional desses programas tem valor prático direto para um atacante real, independentemente do ambiente em que foi originalmente escrito.

Por isso, optei por aprofundar a compreensão teórica e técnica de **como** e **por que** esses ataques funcionam, e por **documentar extensivamente as defesas** — que é, no fim das contas, o conhecimento mais aplicável no dia a dia de quem trabalha com segurança da informação.

## Parte 1 — Ransomware

### O que é

Ransomware é um tipo de malware que **restringe o acesso da vítima aos próprios dados**, geralmente por meio de criptografia, e exige um pagamento (resgate, normalmente em criptomoeda) para restaurar esse acesso.

### Como funciona, conceitualmente

1. **Infecção inicial**: o ransomware chega à máquina-alvo normalmente através de phishing (anexos maliciosos em e-mail), exploração de vulnerabilidades em serviços expostos, ou downloads de fontes não confiáveis.
2. **Reconhecimento silencioso**: antes de agir, o malware frequentemente mapeia o sistema de arquivos, identificando unidades locais, pastas compartilhadas de rede e tipos de arquivo de maior valor (documentos, planilhas, bancos de dados, imagens).
3. **Geração e gestão de chaves criptográficas**: a etapa mais crítica. Ransomwares modernos usam criptografia **híbrida**:
   - Geram uma chave simétrica (ex: AES) localmente, usada para criptografar os arquivos rapidamente — criptografia simétrica é computacionalmente muito mais rápida que a assimétrica, essencial quando se precisa cifrar milhares de arquivos em pouco tempo.
   - Essa chave simétrica é então criptografada com uma chave **pública assimétrica** (ex: RSA) cuja chave privada correspondente fica apenas com o atacante. Isso impede que a vítima recupere a chave simétrica mesmo analisando o malware, já que a chave privada nunca está presente na máquina infectada.
4. **Criptografia dos arquivos**: o malware percorre os diretórios identificados, cifra os arquivos (geralmente trocando a extensão, ex: `documento.docx` → `documento.docx.locked`), e em muitos casos apaga os originais ou as cópias de sombra (Shadow Copies, no Windows) para impedir restauração fácil.
5. **Nota de resgate**: por fim, deixa um arquivo de texto ou imagem em cada diretório afetado (ou na área de trabalho), explicando a situação, o valor exigido, prazo e instruções de pagamento/contato.

### Por que é tão eficaz

- A criptografia bem implementada é, na prática, **irreversível sem a chave privada** — não existe "atalho matemático" viável para quebrá-la em tempo hábil.
- Muitas organizações descobrem o ataque só depois que a criptografia já terminou, quando a janela de reação já passou.
- Backups mal configurados (acessíveis pela mesma rede/credenciais da máquina infectada) também acabam sendo criptografados junto, eliminando a rede de segurança da vítima.

### Variações importantes

- **Ransomware de dupla extorsão**: além de criptografar, o atacante também **exfiltra** (copia) os dados antes de cifrá-los, ameaçando vazá-los publicamente mesmo que a vítima tenha backup e não precise pagar pelo "desbloqueio".
- **Wiper disfarçado de ransomware**: alguns ataques não têm intenção real de restaurar os dados (não há chave de descriptografia funcional) — o objetivo é puramente destrutivo, usando a fachada de ransomware como distração ou pressão psicológica.

## Parte 2 — Keylogger

### O que é

Um keylogger é um programa que **registra as teclas digitadas** pelo usuário, de forma oculta, com o objetivo de capturar informações sensíveis como senhas, números de cartão, mensagens privadas e dados bancários.

### Como funciona, conceitualmente

1. **Captura de eventos de teclado**: o keylogger se conecta ao sistema em um nível que intercepta eventos de teclado antes (ou paralelamente) a eles chegarem ao aplicativo em foco. Isso pode ocorrer via:
   - **Hooks de API do sistema operacional** (no Windows, por exemplo, através de `SetWindowsHookEx` com o tipo `WH_KEYBOARD_LL`), que permitem a um processo "escutar" todo evento de tecla do sistema.
   - **Bibliotecas de automação/acessibilidade** (como `pynput` em Python), que no nível de sistema operacional acabam utilizando mecanismos equivalentes de hook.
   - Em casos mais avançados, via drivers de kernel (nível mais baixo e mais difícil de detectar, mas também mais complexo de implementar).
2. **Armazenamento temporário**: as teclas capturadas são normalmente mantidas em um buffer e gravadas periodicamente em um arquivo local, geralmente com algum contexto (qual janela/aplicativo estava em foco), para facilitar depois separar, por exemplo, credenciais digitadas em um site de banco.
3. **Técnicas de furtividade (evasão de detecção)**: para não ser percebido, um keylogger malicioso tipicamente busca:
   - Não aparecer na lista de processos visíveis de forma óbvia (nomes de processo disfarçados como serviços legítimos do sistema).
   - Não criar janelas ou ícones na bandeja do sistema.
   - Rodar com inicialização automática (persistência), geralmente via chaves de registro do Windows ou tarefas agendadas.
   - Evitar escrita constante em disco (que poderia ser notada por software de monitoramento), optando por gravar em memória e descarregar periodicamente.
4. **Exfiltração dos dados**: o diferencial de um keylogger realmente perigoso é como ele **tira** os dados capturados da máquina da vítima sem que ela perceba — por exemplo, enviando o conteúdo periodicamente por e-mail, para um servidor remoto controlado pelo atacante, ou por outros canais encobertos (DNS tunneling, por exemplo, em casos mais sofisticados).

### Por que é perigoso mesmo sendo "simples" tecnicamente

- Tecnicamente, capturar teclas é uma tarefa bem mais simples do que um ransomware funcional — e justamente por isso é um dos malwares mais comuns em kits de "crimeware" vendidos prontos na dark web.
- É extremamente eficaz contra credenciais que dependem apenas de senha, sem um segundo fator de autenticação independente, já que captura a senha no momento exato da digitação.
- Pode operar por longos períodos sem ser percebido, já que não costuma causar lentidão perceptível ou comportamento visivelmente anômalo no sistema.

## Reflexão sobre defesa

As defesas contra esses dois tipos de ataque se sobrepõem bastante, já que ambos dependem, em algum momento, de alguma forma de acesso inicial ao sistema — geralmente via engenharia social.

### Contra Ransomware

- **Backups 3-2-1**: 3 cópias dos dados, em 2 mídias diferentes, com 1 cópia fora da rede/offline (air-gapped) — essa última é o que realmente garante recuperação, já que elimina a possibilidade do backup ser criptografado junto.
- **Segmentação de rede**: limitar o quanto um único sistema comprometido consegue "enxergar" e acessar de outros recursos da rede, reduzindo o raio de propagação.
- **Princípio do menor privilégio**: usuários e processos devem ter apenas as permissões estritamente necessárias — um ransomware rodando com permissões de usuário comum tem alcance muito menor do que um rodando como administrador.
- **Patch management**: muitos ransomwares se espalham explorando vulnerabilidades conhecidas e já corrigidas — manter sistemas atualizados fecha essa porta de entrada.
- **EDR/antivírus com detecção comportamental**: soluções modernas detectam o *padrão* de criptografia em massa de arquivos (comportamento atípico), não apenas assinaturas conhecidas de malware.

### Contra Keyloggers

- **Autenticação multifator (MFA) com segundo fator fora do teclado**: um código gerado por aplicativo autenticador ou chave física (FIDO2/U2F) não é capturável por um keylogger, já que não passa pelo teclado da máquina comprometida.
- **Teclados virtuais em contextos sensíveis**: alguns bancos ainda oferecem isso justamente para mitigar captura de teclas físicas (embora tenha limitações contra keyloggers mais avançados que também capturam tela/mouse).
- **Software antivírus/anti-spyware atualizado**: com heurísticas que detectam comportamento típico de hook de teclado não autorizado.
- **Firewalls de saída e monitoramento de tráfego**: já que a exfiltração de dados eventualmente precisa sair da rede, soluções que monitoram tráfego de saída incomum (conexões não usuais, volumes anômalos de dados) podem detectar a atividade mesmo que o keylogger em si não seja percebido.

### Conscientização do usuário (fator comum aos dois)

A grande maioria das infecções por ambos os tipos de malware começa com uma ação humana: abrir um anexo malicioso, clicar em um link de phishing, ou baixar um executável de fonte não confiável. Por isso, treinamento recorrente de conscientização de segurança é, na prática, uma das defesas de maior custo-benefício que uma organização pode implementar.

## Aprendizados

O ponto que mais me chamou atenção estudando esse tema foi o conceito de **dupla extorsão** em ataques de ransomware. Antes de pesquisar a fundo, eu imaginava o ransomware como uma ameaça relativamente "simples": o atacante criptografa os arquivos, e a única forma de recuperá-los seria pagando pelo resgate — ou seja, se a vítima já tivesse um bom backup, o ataque perderia praticamente todo o seu poder de pressão.

A dupla extorsão muda completamente essa lógica. Ao perceber que empresas bem preparadas (com backups consistentes) simplesmente restauravam os dados e ignoravam a cobrança, os grupos de ransomware passaram a **roubar os dados antes de criptografá-los**, criando uma segunda forma de pressão: mesmo que a vítima recupere o acesso aos próprios arquivos sem pagar nada, ela ainda corre o risco de ter informações sensíveis (contratos, dados de clientes, informações financeiras) vazadas publicamente ou vendidas para outros criminosos.

Isso me fez entender que ter backup, sozinho, **não é mais suficiente** como estratégia de defesa completa — é uma condição necessária, mas não elimina o risco do incidente como um todo. Na prática, isso reforça por que medidas como segmentação de rede e detecção precoce (identificar a exfiltração de dados *antes* que ela se complete, através de monitoramento de tráfego de saída incomum) são tão importantes quanto o próprio backup: o objetivo passa a ser impedir que o atacante consiga sequer copiar os dados para fora da rede, e não só garantir que dá para recuperá-los depois.

Ao estudar esse conceito, lembrei de um caso recente envolvendo a Binance e fui pesquisar mais a fundo para confirmar os detalhes antes de citá-lo aqui — o que acabou sendo, por si só, um aprendizado interessante. Encontrei dois episódios distintos envolvendo a empresa: um roubo massivo de criptomoedas (na casa de bilhões de dólares), aparentemente iniciado pelo comprometimento do notebook de um engenheiro, e, separadamente, uma alegação de vazamento de dados feita por um grupo de extorsão que cobrava um pagamento para não divulgar informações de usuários. A Binance negou publicamente que esse segundo caso envolvesse uma invasão real de seus sistemas, afirmando que dados desse tipo costumam vir de ataques de phishing contra usuários individuais, não de uma violação na própria empresa.

Nenhum dos dois casos é, tecnicamente, um ransomware clássico com criptografia de arquivos — mas o segundo episódio ilustra bem como a lógica da extorsão por ameaça de vazamento (o núcleo da "dupla extorsão") passou a ser usada por grupos criminosos mesmo fora do contexto estrito de um ataque de ransomware, bastando a ameaça (comprovada ou não) de divulgar dados sensíveis para gerar pressão sobre a vítima. Isso reforça um ponto importante: a defesa contra extorsão digital não se resume a proteger sistemas contra criptografia maliciosa, mas também a proteger a reputação e a confiança de usuários contra a mera *alegação* de um vazamento, verdadeiro ou não.

## Referências

- [Python – Documentação Oficial](https://docs.python.org/3/)
- [Cryptography (Fernet) – Documentação](https://cryptography.io/en/latest/fernet/)
- [pynput – Biblioteca de Captura de Teclado](https://pynput.readthedocs.io/)
- [smtplib – Envio de E-mails com Python](https://docs.python.org/3/library/smtplib.html)
