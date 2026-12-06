# Prazo pós-quântico cai de 2029 para 2027 em rede de infraestrutura

_2026-12-05 · noticia_

Esta apostila explica o anúncio da Cloudflare de que vai ficar totalmente pós-quântica em 2027, dois anos antes do prazo anterior de 2029. Você vai entender a diferença entre cifragem e autenticação, por que a cifragem já avançou e a autenticação ainda não, e como cada etapa aparece no cronograma. Também vai ver o que a Cloudflare já faz pelo tráfego de quem usa a empresa e o que pode conferir no painel e nos servidores hoje. Ao final, você sabe ler os números com o recorte certo e começar a mapear a sua própria dependência de RSA e curva elíptica.

## O fato

A Cloudflare, empresa de infraestrutura da internet, anunciou que vai ficar totalmente pós-quântica em 2027. Antes, o prazo era 2029. A empresa diz que a pesquisa acelerada por IA tornou a migração mais urgente e, por isso, antecipou o calendário em dois anos.

Segundo o anúncio, a Cloudflare vai mover todo sistema que depende de RSA ou de curva elíptica, juntos chamados às vezes de criptografia clássica, para criptografia pós-quântica. Ela afirma que já protege 73% das conexões feitas por navegadores para a sua rede com criptografia pós-quântica e que está pronta para fazer essa troca.

## Por que isso importa

Para entender o anúncio, veja o que protege uma conexão segura. Sites e serviços usam criptografia de chave pública, como RSA e curva elíptica, para trocar segredos e provar identidade. A preocupação de longo prazo é que computadores quânticos suficientemente grandes possam quebrar esses métodos. A criptografia pós-quântica é um conjunto de algoritmos desenhados para resistir a esse tipo de ataque.

A Cloudflare começou a migrar em 2016, e o motivo era justamente o computador quântico. Agora, a empresa aponta um segundo motivo: a pesquisa acelerada por IA. Ela cita uma declaração conjunta da NSA, da CISA e do Escritório do Diretor Nacional de Segurança Cibernética dos EUA, segundo a qual novas descobertas podem afetar a segurança de parte da criptografia em uso. A mesma declaração diz que os avanços recentes não representam uma ameaça imediata e generalizada a essa criptografia, mas pede que governo e indústria atualizem a infraestrutura digital com rapidez.

## Cronograma da migração

![Três marcos do cronograma da Cloudflare, do fim de 2026 ao segundo trimestre de 2027.](figuras/03-cronograma-da-migracao.png)

_Três marcos do cronograma da Cloudflare, do fim de 2026 ao segundo trimestre de 2027._

- Até o fim de 2026: os componentes-chave da empresa, como a sua autoridade certificadora interna, passam a suportar criptografia pós-quântica. Essa etapa destrava a migração do restante da empresa.
- Primeiro trimestre de 2027: a Cloudflare fica pronta para emitir certificados Merkle Tree (MTC) pós-quânticos, para dar suporte à WebPKI e à sua futura autoridade certificadora.
- Segundo trimestre de 2027: as interfaces internas e as voltadas ao cliente passam a suportar tokens JWT pós-quânticos e TLS e SSH pós-quânticos, com criptografia e autenticação.
- Ao longo de 2027: todos os produtos da Cloudflare e a sua infraestrutura interna ficam totalmente pós-quânticos. A empresa também vai exigir que fornecedores críticos usem criptografia pós-quântica para proteger os dados dela.

## Cifragem primeiro, autenticação depois

Migrar uma infraestrutura tem duas partes. A cifragem protege o que você envia, para que só o destinatário consiga ler. A autenticação prova com quem você está falando. A Cloudflare migrou a cifragem primeiro, e isso foi uma decisão. Alguém pode gravar tráfego criptografado hoje e guardá-lo até encontrar uma forma de quebrá-lo. Por isso, dados que precisam ficar privados por anos precisam de criptografia pós-quântica já.

A autenticação é diferente. Quebrá-la no futuro não expõe conversas que já aconteceram. Por isso, ela podia vir em segundo lugar, desde que fosse feita antes de alguém conseguir quebrá-la. A empresa diz que a pesquisa com IA mudou esse cálculo, porque trocar todos os sistemas da internet pode levar anos. Hoje, as conexões ainda usam certificados clássicos para provar quem está do outro lado, e é nessa parte que o prazo aperta.

## Como a proteção chega ao seu tráfego

![Como a proteção pós-quântica chega ao tráfego: visitante, Cloudflare e servidor de origem.](figuras/05-como-a-protecao-chega-ao-seu-trafego.png)

_Como a proteção pós-quântica chega ao tráfego: visitante, Cloudflare e servidor de origem._

A Cloudflare atua como camada de proteção na frente do tráfego de quem usa a empresa. Isso permite que a conexão entre o visitante e a Cloudflare use criptografia pós-quântica mesmo antes de o servidor do site suportar. Segundo a empresa, essa criptografia está ativa por padrão desde 2022, na conexão entre o visitante e a Cloudflare.

O painel da Cloudflare também mostra quanto do tráfego de um domínio está protegido com criptografia pós-quântica. Essa informação ajuda a acompanhar a situação do seu próprio domínio, sem depender do número geral da empresa.

## Conexão com o servidor de origem e Cloudflare Tunnel

O servidor de origem é o computador onde o site realmente roda. Segundo a Cloudflare, a conexão entre a Cloudflare e os servidores de origem já suporta criptografia e autenticação pós-quânticas com CA privada.

Se o servidor de origem ainda não estiver pronto para a migração, a alternativa é colocá-lo atrás do Cloudflare Tunnel. Esse produto leva a conexão por um túnel protegido por criptografia pós-quântica já hoje. A autenticação pós-quântica do túnel, segundo a empresa, virá em breve.

## Redes corporativas e acesso administrativo

Para empresas, o Cloudflare One, plataforma SASE da Cloudflare, suporta acordo de chave pós-quântico em todos os pontos de entrada e saída da rede, incluindo IPsec. A empresa está adicionando suporte a certificados pós-quânticos nesse produto.

Para o acesso administrativo a servidores que usam criptografia pós-quântica, o produto indicado é o Access for Infrastructure SSH. Ele também está sendo atualizado para suportar certificados de cliente pós-quânticos.

## Certificados Merkle Tree (MTC)

A migração dos certificados TLS depende de um novo desenho da PKI com Merkle Tree Certificates. Os navegadores usam a WebPKI, o sistema de certificados que confere a identidade de um site. A Cloudflare ajudou a padronizar esses certificados e, segundo a empresa, concluiu com sucesso um piloto com o Chrome. O próximo passo é deixar os MTC disponíveis para toda a internet.

A Cloudflare planeja emitir os primeiros MTC no início de 2027, e a emissão será gratuita, como todas as atualizações pós-quânticas da empresa. O tráfego de nomes de host que passam pela Cloudflare será protegido com certificados pós-quânticos.

## Os números

![73% das conexões feitas por navegadores para a Cloudflare já usam criptografia pós-quântic](figuras/09-os-numeros.png)

_73% das conexões feitas por navegadores para a Cloudflare já usam criptografia pós-quântic_

- 73%: parcela das conexões feitas por navegadores para a Cloudflare que já usam criptografia pós-quântica. Vale para a cifragem dessas conexões, não para a autenticação, que ainda usa certificados clássicos.
- 2029: prazo anterior da Cloudflare para ficar totalmente pós-quântica. Foi antecipado para 2027.
- 2027: novo prazo para todos os produtos e para a infraestrutura interna. É dois anos antes do plano anterior.
- 2016: início da migração da Cloudflare para criptografia pós-quântica, motivada na época pelos computadores quânticos.
- 2019: início da migração do TLS para criptografia pós-quântica, o protocolo que protege as conexões com sites.
- 2022: início da colaboração para redesenhar a WebPKI em torno de certificados pós-quânticos. Também é o ano em que a criptografia pós-quântica passou a ser padrão na conexão entre o visitante e a Cloudflare.

## O que muda para você

Exemplo: imagine um site cujo tráfego passa pela Cloudflare, mas cujo servidor de origem ainda não suporta criptografia pós-quântica. A conexão entre o visitante e a Cloudflare já usa criptografia pós-quântica por padrão. A conexão entre a Cloudflare e o servidor pode passar pelo Cloudflare Tunnel, que a leva por um túnel protegido por criptografia pós-quântica. O certificado que o visitante vê, porém, continua clássico até que os certificados pós-quânticos cheguem, o que a empresa prevê para o início de 2027.

## O que fazer hoje

1. Abra o painel da Cloudflare e veja quanto do tráfego do seu domínio é criptografado de forma pós-quântica. Resultado esperado: o painel mostra essa parcela para o domínio.
2. Se o seu servidor de origem ainda não suporta criptografia pós-quântica, coloque-o atrás do Cloudflare Tunnel. Resultado esperado: a conexão entre a Cloudflare e o servidor passa a usar o túnel com criptografia pós-quântica.
3. Se você administra servidores que usam criptografia pós-quântica, faça o acesso administrativo pelo Access for Infrastructure SSH. Resultado esperado: o acesso administrativo passa pelo produto, que está sendo atualizado para certificados de cliente pós-quânticos.

## O que conferir

- Cifragem e autenticação são etapas diferentes. A cifragem já está migrada para boa parte do tráfego, mas os certificados que provam a identidade ainda são clássicos.
- Os 73% valem para as conexões feitas por navegadores para a Cloudflare no momento do anúncio. Eles não dizem nada sobre a internet inteira nem sobre os seus próprios sistemas.
- Segundo a declaração citada pela empresa, os avanços recentes não representam uma ameaça imediata e generalizada. A Cloudflare fala em descobertas que afetam parte da criptografia em uso, e não em um ataque em andamento.
- Proteger o tráfego que passa pela Cloudflare não protege sozinho os seus sistemas internos. Servidores de origem, certificados e acessos administrativos entram na conta separadamente.
- Os prazos são da Cloudflare, para os sistemas dela. Quem usa a empresa deve ler o cronograma como o plano dela, e não como um prazo para o seu próprio ambiente.
- Os certificados MTC estão previstos para o início de 2027. Antes disso, não conte com eles na sua migração.

## Glossário

- Criptografia clássica: métodos como RSA e curva elíptica, usados hoje em conexões e certificados, mas que computadores quânticos poderiam quebrar.
- Criptografia pós-quântica: algoritmos desenhados para resistir a ataques de computadores quânticos.
- RSA: método de criptografia de chave pública usado em conexões e certificados.
- Curva elíptica: outra família de criptografia de chave pública, com papel semelhante ao do RSA.
- Cifragem: transformar dados para que só quem tem a chave consiga lê-los.
- Autenticação: provar quem é o outro lado de uma conexão.
- Certificado: documento digital que associa uma chave a uma identidade, como o nome de um site.
- Autoridade certificadora (CA): entidade que emite e assina certificados.
- WebPKI: sistema de certificados que os navegadores usam para checar a identidade de um site.
- Merkle Tree Certificate (MTC): tipo de certificado que a Cloudflare ajudou a padronizar.
- Servidor de origem: o servidor onde o site realmente roda, por trás de uma camada de proteção.
- TLS: protocolo que protege a conexão entre o navegador e um site.
- JWT: formato de token usado para transmitir informações de identidade e autorização.
- Gravar agora, decifrar depois: guardar tráfego criptografado hoje para tentar quebrá-lo no futuro.

## Para onde ir depois

- Veja no painel da Cloudflare quanto do seu tráfego já é criptografado de forma pós-quântica e acompanhe essa parcela ao longo do tempo.
- Acompanhe o primeiro marco do cronograma, previsto para o fim de 2026, com os componentes-chave da autoridade certificadora interna.
- Leia o anúncio original no blog da Cloudflare, que detalha os Merkle Tree Certificates e a autoridade certificadora pós-quântica.

## Além do vídeo

- A Cloudflare vai exigir que fornecedores críticos usem criptografia pós-quântica para proteger os dados da empresa.
- O Cloudflare One suporta acordo de chave pós-quântico em todos os on-ramps e off-ramps, incluindo IPsec, e a empresa está adicionando certificados pós-quânticos ao produto.
- As conexões entre a Cloudflare e os servidores de origem já suportam autenticação pós-quântica com CA privada.
- O Cloudflare Tunnel terá autenticação pós-quântica em breve, além da criptografia que já oferece.
- O Access for Infrastructure SSH está sendo atualizado para suportar certificados de cliente pós-quânticos.
- A Cloudflare diz que sua implementação de criptografia pós-quântica sempre foi oferecida sem custo adicional a todos os clientes.
- Em 2017, a Cloudflare publicou seu primeiro post sobre criptografia pós-quântica, anunciando código aberto para o tema.
- Dez anos atrás, dois anos depois de melhorar a segurança da internet com o Universal SSL, a Cloudflare decidiu apostar na criptografia pós-quântica.
- A Cloudflare trabalha com órgãos de padronização, fornecedores terceiros e projetos de software aberto para levar a autenticação pós-quântica a toda a internet.
- Todas as equipes da empresa vão participar da migração, como já fizeram em outras mudanças grandes, como em interrupções de serviço.
