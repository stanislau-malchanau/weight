---
title: Política de Privacidade do Peso e IMC
lang: pt
---

# Política de Privacidade do BMI Calculator: Weight Journal

*Esta é uma tradução. Se ela divergir da [versão em inglês](../privacy), prevalece a versão em inglês.*

Data de vigência: 2026-12-06

Esta política explica como o BMI Calculator: Weight Journal (exibido como "Peso e IMC" na sua Tela de Início, o "App"), desenvolvido por Stanislau Malchanau ("nós"), trata as suas informações. Em resumo: **não coletamos, vendemos nem compartilhamos seus dados pessoais. Seu peso e suas medidas corporais ficam no seu iPhone e na Saúde da Apple, se você conectá-la. Nenhum número sobre o seu corpo é enviado para nós, para as nossas estatísticas de uso ou para qualquer outra pessoa. O App não é um dispositivo médico e não dá aconselhamento médico.**

## 1. Dados que o App guarda

O App guarda no seu dispositivo: suas pesagens (o peso, a unidade em que você o digitou, a data, o horário e o fuso horário, uma nota opcional e de onde ela veio, por exemplo digitada no App, vinda da Saúde da Apple ou de um arquivo que você importou), suas medidas de altura e de cintura, o ano e o mês do seu nascimento (ou a data completa, se a Saúde da Apple a tiver), o seu sexo, se o App precisou perguntá-lo (só para pessoas com menos de 20 anos, veja a seção 9), a sua meta (perder, ganhar, manter o peso ou só registrar, com o peso-alvo, o ritmo e as datas), as pausas que você define (com o motivo, como doença, férias ou gravidez), com que frequência e quando você quer se pesar, suas respostas às perguntas da primeira abertura e seus ajustes (unidades, o padrão de IMC, "Sem números", som e vibração). As pesagens apagadas ficam 30 dias em "Apagados recentemente" para que você possa recuperá-las.

Esses registros descrevem o seu corpo, e muitas leis tratam essas informações como dados de saúde. Eles nunca saem do seu dispositivo e dos lugares que você escolhe (a Saúde da Apple, seção 2; um arquivo que você exporta, seção 8). Não operamos servidores que recebam os seus registros, não temos acesso a eles, e o App nunca os envia a um serviço de IA on-line nem a mais ninguém.

## 2. Saúde da Apple

A Saúde da Apple é opcional; o diário funciona sem ela. Se você permitir, o App:

- grava na Saúde da Apple cada pesagem que você adiciona no App, a sua altura, a circunferência da sua cintura e o seu índice de massa corporal, para que outros apps e os apps do seu médico possam usá-los;
- lê da Saúde da Apple o seu peso (por exemplo, de uma balança inteligente ou de outro app), a altura, a circunferência da cintura, o percentual de gordura corporal, a massa magra, a data de nascimento e o sexo biológico, para que as pesagens da sua balança entrem na sua tendência e o seu IMC seja calculado para a sua idade. O App pode ser ativado em segundo plano quando um novo peso chega à Saúde da Apple.

O que o App lê da Saúde da Apple fica no seu iPhone. Os dados de saúde nunca são usados para publicidade ou marketing, nunca são vendidos, nunca são enviados às nossas estatísticas de uso (seção 6), nunca são guardados no iCloud pelo App (seção 3) e nunca são compartilhados com ninguém. A Saúde da Apple guarda e sincroniza os próprios dados de acordo com a Política de Privacidade da Apple (https://www.apple.com/legal/privacy/). Você pode alterar o que o App pode ler e gravar a qualquer momento em Ajustes do iOS > Privacidade e Segurança > Saúde > Peso e IMC, ou no app Saúde.

## 3. iCloud

Se você tiver uma sessão iniciada no iCloud, o App sincroniza apenas os ajustes que não contêm nenhum número sobre o seu corpo (como as unidades, os horários dos lembretes, a frequência das pesagens e "Sem números") pelo CloudKit da Apple, no banco de dados privado da sua própria conta do iCloud, para que eles estejam lá em um telefone novo. Suas pesagens, sua altura e suas outras medidas nunca são guardadas no iCloud pelo App; em um iPhone novo, elas voltam da Saúde da Apple, que as transfere sozinha entre os seus dispositivos. Não podemos ver nem ler os seus dados do iCloud. Quando um ajuste muda, o serviço de push da Apple pode ativar o App para que ele busque a mudança; essa notificação não leva nenhum dado seu. O próprio Backup do iCloud do seu iPhone também pode incluir os dados do App, de acordo com os termos da Apple.

## 4. Notificações, widgets e a Atividade ao Vivo da manhã

Os lembretes para se pesar são agendados no seu iPhone, e só se você permitir notificações. Eles não contêm números. Os widgets leem os dados do App no seu dispositivo; na Tela Bloqueada, eles ocultam os números até o iPhone ser desbloqueado e, no modo "Sem números", não mostram nenhum.

Se você ativar a Atividade ao Vivo da manhã, ela aparece na sua Tela Bloqueada no horário que você escolheu, mesmo quando o App não está aberto. Para isso, o App envia ao nosso pequeno servidor de retransmissão o token de push da Apple para iniciar a Atividade ao Vivo, os dias e o horário que você escolheu e o seu fuso horário. Nenhum peso, nenhum outro número sobre o seu corpo, nenhum nome, e-mail, conta ou identificador do dispositivo é enviado. No horário marcado, o servidor pede ao serviço de push da Apple que inicie a Atividade ao Vivo no seu iPhone. O servidor guarda o token e o horário apenas enquanto a Atividade ao Vivo da manhã estiver ativada e os apaga quando você a desativa. O servidor roda no Cloudflare Workers; como qualquer serviço de internet, a Cloudflare vê o endereço IP de uma solicitação ao entregá-la e pode manter registros técnicos de curta duração para segurança e confiabilidade, de acordo com a própria política de privacidade dela (https://www.cloudflare.com/privacypolicy/), e nós não guardamos esse endereço. Se você desativar as Atividades ao Vivo do App nos Ajustes do iOS, nada é enviado.

## 5. Compras

As assinaturas são vendidas e processadas pela Apple por meio da App Store. Não recebemos seus dados de pagamento. A Apple informa ao App se a sua assinatura está ativa, qual plano você escolheu e o preço dele, se a renovação está ativada e se há uma oferta disponível para a sua Conta Apple; a seção 6 explica o que disso vai para as nossas estatísticas de uso.

## 6. Estatísticas de uso e relatórios de falhas

Para saber quais recursos ajudam e onde o App atrapalha, o App envia sinais de uso anônimos ao TelemetryDeck, um serviço de análise da TelemetryDeck GmbH (Augsburg, Alemanha) com servidores na UE. O código dele é o único código no App que não vem da Apple nem de nós. Um sinal indica uma ação no App: por exemplo, que uma etapa da primeira abertura foi concluída e qual das respostas de múltipla escolha foi escolhida (o que soou familiar, o tipo de meta da lista, quantas vezes por semana você quer se pesar, se você tocou para conectar a Saúde da Apple e se permitiu os lembretes), quanto tempo levou a primeira pesagem, que uma pesagem foi adicionada no App e em qual unidade, que uma meta foi definida (só o tipo dela), que uma tela foi aberta, que um relatório em PDF foi gerado (o período e o número de páginas) ou que um arquivo foi importado (com uma contagem aproximada das linhas), que a tela de assinatura ou uma oferta foi exibida, que um plano foi escolhido, ou que uma assinatura começou, foi renovada, restaurada ou reembolsada, que o App pediu uma avaliação ou, como um código de erro curto, que algo não funcionou, por exemplo que a App Store não respondeu. Ele vem com um registro de horário arredondado para a hora e com detalhes técnicos gerais: as versões do App e do iOS, o modelo do dispositivo, o idioma, a região e o fuso horário, e ajustes de tela e de acessibilidade, como o modo escuro ou o tamanho do texto. Quando uma assinatura começa ou é renovada, o sinal também traz o plano, o preço convertido em dólares americanos, a moeda e o país da sua App Store, para que possamos ver quais planos as pessoas escolhem.

Um sinal nunca contém o seu peso, a sua altura, a sua cintura, o seu IMC, o seu percentual de gordura, o seu peso-alvo, nenhum outro número sobre o seu corpo, a sua idade ou o seu sexo, as suas notas, nada do que o App lê da Saúde da Apple (nem mesmo que uma pesagem chegou por ela), o seu nome, o seu e-mail, a sua Conta Apple ou a sua localização. Sua instalação é identificada apenas por um identificador aleatório que o App mistura com um salt e transforma em hash antes do envio, de modo que os sinais não podem ser associados a você nem seguir você entre apps. O TelemetryDeck não guarda endereços IP e não usa cookies. Olhamos para esses sinais apenas como estatísticas para melhorar o App; não os vendemos, não os compartilhamos com anunciantes e não os usamos para rastrear você. O App não contém código de publicidade ou de rastreamento e não rastreia você em outros apps ou sites.

Além disso, se você optar por compartilhar análises com desenvolvedores de apps em Ajustes do iOS > Privacidade e Segurança > Análise e Melhorias, a Apple pode nos fornecer estatísticas de uso e relatórios de falhas agregados e anônimos. Eles não identificam você.

## 7. Game Center

Se você tiver uma sessão iniciada no Game Center, as conquistas por se pesar com regularidade são informadas ao Game Center da Apple na sua conta do Game Center e tratadas de acordo com a Política de Privacidade da Apple. Uma conquista diz apenas que uma sequência ou um marco foi alcançado; nenhum peso nem outro número sobre o seu corpo é enviado, e não há placares. Não recebemos a sua identidade do Game Center.

## 8. Importação e o relatório em PDF

A importação de um arquivo CSV de outro app de peso e um relatório em PDF de um período para o seu médico são feitos no seu dispositivo. O App lê apenas o arquivo que você escolhe, e um relatório vai apenas para onde você o enviar pelo menu de compartilhamento; ele contém as pesagens, a altura, a idade, o sexo e a meta daquele período, então compartilhe-o apenas com pessoas em quem você confia.

## 9. IMC e informações de saúde

O App mostra o seu índice de massa corporal e uma faixa de peso saudável apenas como referência. Ele usa as faixas para adultos da Organização Mundial da Saúde, ou as faixas das autoridades de saúde do Japão, da Coreia ou de Taiwan quando a região do seu iPhone está definida para esses lugares (você pode mudar o padrão nos Ajustes); para pessoas com menos de 20 anos, os percentis de IMC para a idade dos Centros de Controle e Prevenção de Doenças dos EUA (CDC); e a relação cintura-altura. O App não define um peso-alvo para ninguém com menos de 18 anos. O App não é um dispositivo médico, não diagnostica, não trata e não previne nenhuma condição e não dá aconselhamento médico. Converse com um médico antes de mudar o seu peso de propósito, principalmente durante a gravidez, com menos de 18 anos ou convivendo com um transtorno alimentar ou outra condição de saúde.

## 10. O que o App não faz

O App não lê a sua localização, seus contatos, sua fototeca, sua câmera ou seu microfone e não tem conta, login, publicidade, chat nem feed público.

## 11. Crianças

O App não é direcionado a crianças menores de 13 anos e não coleta intencionalmente informações pessoais de ninguém, incluindo crianças menores de 13 anos (ou a idade equivalente no seu país). Tudo o que uma pessoa digita fica no dispositivo dela e na própria Saúde da Apple dela.

## 12. Retenção e exclusão de dados

Os dados ficam enquanto você os mantiver. Você pode apagar uma pesagem no App a qualquer momento; ela espera 30 dias em "Apagados recentemente" e depois desaparece do App. Uma pesagem que o App gravou na Saúde da Apple é apagada lá no mesmo momento (e gravada de novo se você a recuperar); você também pode apagar quaisquer dados de saúde no app Saúde. Você pode apagar tudo o que o App guarda apagando o App e, para os ajustes dele no iCloud, em Ajustes do iOS > [seu nome] > iCloud > Gerenciar Armazenamento da Conta > Peso e IMC. Como não guardamos nenhuma cópia, não há mais nada a apagar do nosso lado. Os sinais de uso são anônimos e não podem ser associados a você, e o nosso servidor de retransmissão não guarda nada sobre você depois que a Atividade ao Vivo da manhã é desativada, então não existe nenhum registro pessoal de nenhum dos dois para consultar ou apagar.

## 13. Seus direitos

Dependendo de onde você mora (por exemplo, pela LGPD no Brasil, pelo GDPR na UE, pelo UK GDPR, pela CCPA/CPRA na Califórnia, pela APPI no Japão ou pela PIPA na Coreia), você pode ter o direito de acessar, corrigir, excluir ou portar seus dados pessoais e de se opor ao tratamento deles ou restringi-lo. Como não guardamos seus dados, você pode exercer esses direitos diretamente no seu dispositivo, na Saúde da Apple e no iCloud, como descrito acima; o relatório em PDF e a exportação da própria Saúde da Apple dão a você as suas pesagens. Você também pode nos contatar com qualquer pedido ou dúvida e pode reclamar à autoridade de proteção de dados do seu país.

Não vendemos nem compartilhamos informações pessoais conforme definido pela CCPA/CPRA.

## 14. Alterações

Se esta política mudar, atualizaremos a data acima e, em caso de mudanças relevantes, avisaremos você no App.

## 15. Contato

Stanislau Malchanau, Belarus
E-mail: 7tam.official@gmail.com
