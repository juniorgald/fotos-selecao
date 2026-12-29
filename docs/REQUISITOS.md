# Requisitos: sistema de seleção de fotos

## Objetivo
O fotógrafo envia as fotos de um ensaio para o sistema, e o cliente seleciona e baixa as que quiser, dentro do limite combinado, se houver.

Este é um projeto de estudo e de portfólio. As decisões técnicas priorizam o aprendizado, usando tecnologias muito usadas no mercado.

## Usuários
- **Fotógrafo:** entra com login, sobe as fotos, define o limite de seleção e envia o link ao cliente.
- **Cliente:** acessa a galeria pelo link, seleciona e baixa as fotos.

## Histórias de usuário

### História 1: Subir fotos
Como fotógrafo, quero subir as fotos para que o cliente possa escolher.

Critérios de aceitação:
- Ao criar uma galeria, o fotógrafo preenche o título, o nome do cliente, a data do ensaio e a quantidade máxima de fotos que o cliente pode selecionar.
- O título e o nome do cliente são obrigatórios; se algum estiver vazio, o sistema não cria a galeria e exibe a mensagem
  "Preencha o título e o nome do cliente".
- A data é opcional; se não for informada, o sistema usa a data do envio das fotos.
- A quantidade máxima é opcional; se não for informada, a galeria não tem limite de seleção.
- Se a quantidade máxima for informada com um valor menor que 1, o sistema não cria a galeria e exibe a mensagem
  "Informe um número maior que zero".
- O título, o nome do cliente e a data aparecem na lista de galerias do fotógrafo, para ele identificar cada envio.
- As fotos enviadas aparecem na galeria do cliente.
- O sistema gera um link exclusivo para a galeria, que o fotógrafo pode copiar e enviar ao cliente.
- O fotógrafo pode copiar o link de uma galeria já criada, a partir da lista de galerias.
- O sistema aceita arquivos .jpg e .png.
- Se um arquivo tiver outro formato, o sistema bloqueia esse arquivo e exibe a mensagem
  "Formato incompatível: envie apenas arquivos .jpg ou .png".
- Ao enviar vários arquivos com alguns inválidos, o sistema sobe os válidos e avisa quais foram bloqueados.

### História 2: Selecionar e baixar fotos
Como cliente, quero selecionar as fotos para baixar só as que eu quero.

Critérios de aceitação:
- Ao clicar numa foto, ela é selecionada; clicando novamente, é desmarcada.
- Ao clicar em "Baixar selecionadas", as fotos escolhidas são salvas no meu dispositivo em um único arquivo .zip.
- Cada foto selecionada tem um botão para ser baixada individualmente, sem zip.
- Ao lado do botão "Baixar selecionadas", a tela mostra a instrução
  "Se o arquivo vier compactado (.zip), toque nele para abrir as fotos".
- Se eu clicar em "Baixar selecionadas" sem nenhuma foto selecionada, aparece a mensagem
  "Selecione pelo menos uma foto".
- Se o link da galeria for inválido ou a galeria não existir mais, aparece a mensagem
  "Galeria não encontrada".

### História 3: Respeitar o limite de fotos
Como cliente, quero saber quantas fotos ainda posso selecionar, para escolher dentro da quantidade combinada com o fotógrafo.

Critérios de aceitação:
- Se a galeria tem limite, a tela mostra quantas fotos já selecionei e quantas posso selecionar (por exemplo, "8 de 20").
- Ao atingir o máximo, o sistema bloqueia novas seleções e exibe a mensagem
  "Limite de fotos atingido".
- Com o limite atingido, ainda posso desmarcar uma foto e marcar outra.
- Se a galeria não tem limite, a tela mostra só a quantidade selecionada (por exemplo, "8 selecionadas") e não bloqueia nenhuma seleção.

### História 4: Entrar no sistema
Como fotógrafo, quero entrar no sistema com e-mail e senha, para que só eu possa criar e gerenciar galerias.

Critérios de aceitação:
- Com e-mail e senha corretos, o sistema abre a área do fotógrafo, com a lista de galerias.
- Com e-mail ou senha incorretos, o sistema não permite o acesso e exibe a mensagem
  "E-mail ou senha incorretos".
- As telas do fotógrafo (criar, listar e apagar galerias) só abrem com login; sem login, o sistema leva à tela de entrada.
- O fotógrafo pode sair do sistema; depois de sair, precisa entrar de novo para acessar a área dele.

### História 5: Apagar galeria
Como fotógrafo, quero apagar uma galeria, para remover envios errados ou antigos.

Critérios de aceitação:
- Cada galeria na lista tem a opção "Apagar".
- Antes de apagar, o sistema pede confirmação.
- Ao confirmar, a galeria e suas fotos são removidas, e o link dela deixa de funcionar.
- Ao cancelar, nada é apagado.

## Regras de negócio
- RN01: só são aceitos arquivos .jpg e .png.
- RN02: cada galeria tem um link exclusivo.
- RN03: o cliente acessa a galeria sem login, só pelo link.
- RN04: se a galeria tem limite, o cliente não pode selecionar mais fotos que o limite; sem limite, pode selecionar todas.
- RN05: título e nome do cliente são obrigatórios; a data é opcional e, se vazia, assume a data do envio; a quantidade máxima é opcional e, se vazia, a galeria não tem limite.
- RN06: só o fotógrafo logado cria, lista e apaga galerias.
- RN07: o download em lote é entregue em um único arquivo .zip; o cliente também pode baixar cada foto selecionada individualmente.

## Requisitos não funcionais
- RNF01: o sistema é uma aplicação web: API REST em Spring Boot e front-end em React.
- RNF02: cada foto enviada pode ter no máximo 10 MB.
- RNF03: cada galeria pode ter no máximo 200 fotos.
- RNF04: o link da galeria usa um código aleatório, impossível de adivinhar.
- RNF05: a galeria mostra miniaturas, e o download entrega a foto original.
- RNF06: o cliente consegue selecionar e baixar pelo celular.
- RNF07: a senha do fotógrafo é guardada criptografada (hash), nunca em texto puro.
- RNF08: os dados são guardados em PostgreSQL, com o esquema criado por Flyway.
- RNF09: o PostgreSQL roda em um container Docker, configurado com Docker Compose.
- RNF10: os dados recebidos pela API são validados com Bean Validation.

## Decisões
- Acesso do cliente: link exclusivo, sem conta.
- Acesso do fotógrafo: e-mail e senha, com uma conta criada na configuração do sistema.
- Autenticação do fotógrafo: sessão ou JWT, a definir ao implementar a História 4.
- Tecnologia: Java com Spring Boot, PostgreSQL com Flyway, Bean Validation, React no front-end e Docker.
- Download: .zip para várias fotos e download individual por foto, como fazem Pixieset, Picdrop e Pic-Time.
- Limite de seleção: definido na criação da galeria e opcional; sem número, não há limite.
- Ordem de programação: 1 (Subir fotos), 2 (Selecionar e baixar), 3 (Respeitar o limite), 4 (Entrar no sistema), 5 (Apagar galeria).

## Limitações do MVP
- Quem tiver o link consegue ver as fotos.
- Só existe uma conta de fotógrafo, sem cadastro público.
- Não é possível apagar uma foto isolada, só a galeria inteira.
- O limite não pode ser alterado depois de criada a galeria.
- O .zip pode exigir que o cliente toque no arquivo para abrir; o comportamento varia entre aparelhos.

## Fica para depois
- Tratamento das fotos
- Expiração do link
- Senha da galeria e PIN de download
- Cadastro público de fotógrafos
- Apagar foto individual
- Editar o limite e os dados de uma galeria já criada
- E-mail ou telefone do cliente e campo de observações na galeria
- Download em fila, uma foto por vez, sem zip
- Entrega por Google Drive ou Dropbox e envio do .zip por e-mail