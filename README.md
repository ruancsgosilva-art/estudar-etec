# Simulado ETEC Pro

Plataforma independente de preparação para o Vestibulinho. Não representa nem possui vínculo institucional com o Centro Paula Souza ou qualquer unidade ETEC.

## O que já funciona

- Banco inicial de 62 questões autorais com cinco alternativas, gabarito, explicação, dica, dificuldade, matéria e assunto.
- Simulado personalizável por matérias, dificuldade, quantidade e tempo, com alternativas embaralhadas, marcação, navegação e salvamento de sessão no navegador.
- Treino por matéria, assunto e nível, incluindo filtros de inéditas e questões erradas.
- Correção comentada, dicas que anulam a questão, revisão posterior de erros e anuladas, e recomendações baseadas nas tentativas locais.
- Guia de estudos, aulas em texto, histórico, gráficos de progresso, conquistas, configurações de fonte e exportação de cópia dos dados.
- Pagina Estudos com uma aula animada original e voz em portugues sincronizada cena por cena. Usa uma voz masculina do navegador quando houver uma disponivel.
- Seis imagens da aula em videoaula-porcentagem-cena-1.png ate videoaula-porcentagem-cena-6.png; roteiro em roteiro-video-porcentagem.md.
- Interface responsiva com navegação por teclado e preferência por movimento reduzido.

## Arquivos

- `videoaulas/`: 66 vídeos MP4 (6 áreas, cerca de 22 MB), reproduzidos na página Estudos. Envie a pasta inteira junto com os demais arquivos.
- `index.html`: estrutura e ponto de entrada.
- `styles.css`: estilos e identidade visual.
- `questions.js`: questões, gabaritos, habilidades, dicas e metadados do banco inicial.
- `app.js`: telas, simulados, correção, persistência, revisão, busca e histórico.
- `index.before-modular.html`: cópia integral anterior à separação dos arquivos, para recuperação.

O projeto não depende de frameworks nem de etapa de build. Para estudar, abra `index.html` em um navegador moderno. Para publicação, envie esses quatro arquivos principais ao GitHub Pages ou a outra hospedagem estática, mantendo-os juntos no mesmo diretório.

## Dados e limitações importantes

As contas individuais, login, recuperação de senha, banco remoto, sincronização entre dispositivos e painel administrativo ainda não foram implementados. O progresso é guardado somente no `localStorage` deste navegador. Gere uma cópia em Configurações para fazer backup; limpar os dados do navegador pode apagar o histórico.

O banco tem 62 questões e ainda é pequeno para gerar provas variadas. O modo “Simulado completo” usa 50 por tentativa e prioriza as menos usadas; a ordem das questões e das alternativas muda. Algumas aulas de texto estão identificadas como resumo ou em preparação. Há 66 videoaulas curtas, sem narração, na pasta videoaulas/, exibidas em Estudos. Não há IA conectada.

“VER DICA” pede confirmação, anula a questão na tentativa, bloqueia a resposta e exclui a questão do aproveitamento. Questões anuladas aparecem separadas no resultado e podem ser consultadas depois em Revisar erros e anuladas. Questões em branco continuam no denominador do resultado do simulado.

As respostas corretas e explicações estão no JavaScript entregue ao navegador junto com o banco local. Para uma plataforma pública com gabarito protegido, as questões e a correção precisam migrar para um backend, com gabaritos fora do cliente e validação no servidor. Não colete dados pessoais nem anuncie sincronização de conta nesta versão.

## Próximos passos para uma versão de produção

1. Instalar Node.js LTS e definir uma arquitetura de frontend/backend.
2. Migrar questões e tentativas para PostgreSQL/Supabase; proteger gabaritos e configurar políticas RLS revisadas.
3. Implementar autenticação de conta e persistência remota por usuário.
4. Aumentar e revisar o banco original, ampliar Ciências, História, Geografia e Inglês, e adicionar fluxo administrativo protegido.
6. Executar testes automatizados, de navegador, acessibilidade, segurança e responsividade antes de publicar.

## Verificação feita nesta etapa

Foi verificada a sintaxe dos dois arquivos JavaScript, a consistência dos metadados de todas as 62 questões, as cinco alternativas e os índices de resposta. Também foi exercitado o cálculo da pontuação com respostas corretas, erradas, em branco e anuladas: a questão anulada ficou fora do denominador. O CSS passou por uma verificação estrutural de chaves. Não foi possível abrir a página no navegador nesta sessão; portanto, responsividade e interações visuais ainda precisam de validação manual.

O projeto é estático e não precisa de Node.js para executar. Tentamos baixar o runtime para fazer uma verificação adicional, mas a conexão de download do ambiente bloqueou a transferência. Como a página não usa dependências npm, publique os arquivos diretamente em hospedagem estática.

## Revisão de regras e contas

Foi adicionada uma tela de aviso e aceite antes do primeiro uso, junto com páginas de regras de uso e privacidade. O aceite é registrado somente no navegador e não identifica uma pessoa. A área Conta explica que cadastro, login e sincronização ainda não estão ativados. Não peça nem digite senhas ou dados pessoais nesta versão.

O simulado completo agora permite escolher a quantidade de questões, matérias, dificuldade e duração. A tela avisa e permite confirmar quando os filtros disponibilizam menos questões que a quantidade pedida. Em Configurações também há uma ação confirmada para apagar progresso e dados locais do site neste navegador.

Consulte AUDITORIA.md para a lista completa do que já funciona e do que ainda depende de autenticação, banco remoto, segurança no servidor, contato de suporte e revisão antes de abrir contas.
