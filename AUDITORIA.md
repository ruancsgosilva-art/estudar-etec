# Auditoria do Simulado ETEC Pro

Atualizada em 28/11/2026. Esta auditoria descreve os arquivos locais; a versão no GitHub só muda depois que eles forem enviados e publicados.

## Acrescentado nesta revisão

- Tela inicial obrigatória com o aviso de que o projeto é independente, não oficial e sem vínculo com o Centro Paula Souza ou qualquer ETEC.
- Aceite explícito das regras antes de usar o site. A escolha fica salva apenas no navegador.
- Páginas de regras de uso e aviso de privacidade, acessíveis antes e depois do aceite.
- Área “Conta” que explica com clareza que cadastro, login e sincronização ainda não estão ativos.
- Avisos para não inserir senha ou dados pessoais enquanto não existir um serviço de contas configurado.
- Simulado personalizado por quantidade, matérias, dificuldade e duração, respeitando o total disponível com os filtros.
- Botão para apagar o progresso, cópia local, sessão em andamento e aceite armazenados neste navegador, com confirmação.
- Página Estudos com uma aula animada original de porcentagem, professora ilustrada, explicação por cenas, legendas e controles de animação.
- Narração opcional pelo sintetizador de voz português do navegador. O GIF é silencioso; a voz pode variar conforme o dispositivo.
- Roteiro completo da aula em roteiro-video-porcentagem.md, ligado à biblioteca.

Os textos de regras e privacidade descrevem a versão atual. Eles avisam que o canal de contato ainda não foi configurado e não declaram conformidade legal.

## O que já existe

- 62 questões com cinco alternativas, gabarito comentado, matéria, assunto, dica e dificuldade.
- Simulado cronometrado, treinos, revisão, progresso, histórico local, guia de estudo e conquistas.
- Dica que anula a questão e a retira do cálculo da tentativa.
- Interface separada em HTML, CSS, dados e lógica JavaScript.
- Aviso de independência, agora também apresentado antes do primeiro uso.

## O que ainda falta para cumprir o pedido completo

1. **Contas reais:** cadastro, login, sair, recuperação de senha, perfil e aceite associado à conta. A tela atual informa corretamente que isso ainda não foi ativado.
2. **Servidor e banco:** serviço de autenticação, banco remoto, sincronização segura do histórico entre aparelhos, regras de acesso por usuário e backups.
3. **Segurança do gabarito:** hoje respostas e explicações ficam nos arquivos JavaScript públicos. Para proteger o gabarito, correção e questões precisam ser validadas no servidor.
4. **Administração:** painel para editar e publicar questões e aulas, com autorização conferida pelo servidor.
5. **Conteúdo:** o banco ainda é pequeno; parte das aulas está resumida ou em preparação. A aula animada é uma primeira amostra, ainda não um MP4 gerado por IA nem uma narração gravada.
6. **Preparação legal e de privacidade:** configurar um contato real e revisar os textos e o tratamento de dados antes de abrir contas, com atenção especial a estudantes menores de idade.
7. **Verificação de publicação:** conferir a nova versão no GitHub Pages depois do envio, incluindo celular, cadastro e integração com banco quando estiverem configurados.

## Dependências externas

O GitHub Pages hospeda arquivos estáticos e não fornece autenticação nem banco de dados. Para ativar contas de verdade, será preciso criar e configurar um serviço externo, definir as regras de segurança no servidor e só então disponibilizar os campos de cadastro. Não há credenciais nem serviço externo configurados neste projeto.

## Como testar a revisão

Abra index.html. Na primeira visita, marque o aceite e continue. Use os botões de regras, privacidade e Conta para conferir as informações. Para ver novamente a tela inicial de aceite, remova a chave etecpro_rules do armazenamento local deste site no navegador.

## Videoaulas por tópico

A página Estudos agora tem uma biblioteca com 66 videoaulas curtas (Português, Matemática, Ciências, História, Geografia e Habilidades gerais) na pasta videoaulas/. Os vídeos são silenciosos e ainda não têm legendas; revise conteúdo e direitos de cada elemento antes de publicar. Não foi possível abrir a página no navegador nesta sessão: teste o player no celular e no computador.
