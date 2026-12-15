# Forkeazando

<p align="center">
  <strong>Entre o que era certo e o que ainda pode ser.</strong>
</p>

<p align="center">
  Uma visual novel sobre Engenharia de Computação, vida universitária e as consequências de tentar dar conta de tudo.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&amp;logoColor=white" alt="Java 21">
  <img src="https://img.shields.io/badge/JavaFX-21.0.13-7B4D99" alt="JavaFX 21.0.13">
  <img src="https://img.shields.io/badge/Maven-build-C71A36?logo=apachemaven&amp;logoColor=white" alt="Maven">
  <img src="https://img.shields.io/badge/JUnit-5-25A162?logo=junit5&amp;logoColor=white" alt="JUnit 5">
  <img src="https://img.shields.io/badge/Status-Projeto%20conclu%C3%ADdo-2EA44F" alt="Projeto concluído">
  <a href="https://github.com/StheffannyNAlves/Forkeazando/tree/v1.5.0"><img src="https://img.shields.io/badge/Release-v1.5.0-67478C" alt="Versão v1.5.0"></a>
  <a href="https://github.com/StheffannyNAlves/Forkeazando/actions/workflows/tests.yml"><img src="https://github.com/StheffannyNAlves/Forkeazando/actions/workflows/tests.yml/badge.svg?branch=main" alt="Testes Java e JavaFX no GitHub Actions"></a>
</p>

![Menu principal da interface JavaFX, com o campus da UEFP e a paleta roxa e dourada](docs/images/forkeazando-javafx-menu.png)

**Forkeazando** é um jogo narrativo interativo desenvolvido para **MI-Programação (EXA863)**, do curso de Engenharia de Computação da **Universidade Estadual de Feira de Santana — UEFS**, seguindo a metodologia **PBL — Problem-Based Learning**.

A história acontece na **Universidade Estadual do Fork Perdido — UEFP**, uma universidade fictícia inspirada no cotidiano universitário. O jogador acompanha **Tiana ou Miles**, do ingresso na graduação às primeiras decisões profissionais, construindo uma trajetória por meio de escolhas, atributos, vínculos e acontecimentos que reaparecem mais tarde.

O projeto começou no terminal, ganhou persistência e uma campanha mais extensa e chegou ao JavaFX sem abandonar o núcleo construído nas primeiras fases. A documentação técnica completa registra essa evolução, as decisões de arquitetura, apresentação e validação.

> **Status do projeto:** ✅ **Concluído — Fase 3 (v1.5.0).** O Forkeazando teve seu desenvolvimento acadêmico finalizado em **22/11/2026**, com a integração da interface JavaFX, evolução narrativa, persistência, padrões de projeto GoF e testes automatizados. Esta versão representa a entrega final da disciplina MI-Programação (EXA863). Melhorias futuras poderão ser realizadas, mas não fazem parte do escopo desta entrega.

**Acesso rápido:** [Executar](#como-executar) · [Testes](#testes-e-validação) · [Documentação técnica completa](DOCUMENTACAO.md) · [Versão acadêmica v1.5.0](https://github.com/StheffannyNAlves/Forkeazando/tree/v1.5.0)

## O que existe na versão atual

| Elemento | Situação na referência documentada |
|---|---|
| Protagonistas | Tiana e Miles, com nome personalizável e variações narrativas. |
| Campanha | Prólogo, oito capítulos, ramificações do capítulo 5 e evento de esgotamento. |
| Conteúdo cadastrado | **165 cenas e 462 alternativas**, somadas entre todos os caminhos. |
| Roteiro | **13 arquivos de cenas**, mais um arquivo específico de variações dos protagonistas. |
| Apresentação das cenas | **165 cenas com ambiente explicitamente mapeado**, distribuídas por **44 ambientes/variantes**. |
| Conquistas | **6** entradas no catálogo. |
| Colecionáveis | **15** entradas: **7 habilidades e 8 itens**. |
| Desfechos | **5 finais de carreira atuais**; 3 registros antigos mantidos para compatibilidade. |
| Persistência | 3 slots manuais, autosave, progresso permanente e preferências; exclusão de autosave com confirmação. |
| Interfaces | JavaFX na Fase 3; interface de terminal preservada. |

Esses números descrevem o conteúdo cadastrado, não uma única partida: caminhos alternativos, condições e cenas de apoio fazem com que o jogador não veja tudo em um percurso. Os 44 ambientes também são compartilhados entre cenas no mesmo lugar; não há 165 ilustrações diferentes.

### Por que a campanha foi ampliada

A expansão da quantidade de cenas não teve como objetivo aumentar o volume de conteúdo por si só. A intenção narrativa foi dar mais profundidade à experiência universitária: permitir que situações, vínculos e decisões produzissem consequências em momentos posteriores, em vez de funcionarem como episódios isolados. As cenas adicionais sustentam ramificações, passagens de transição, conflitos e retomadas de acontecimentos ao longo dos oito capítulos.

A estrutura também precisava comportar trajetórias acadêmicas distintas — iniciação científica, DTEC e percurso independente — sem reduzir essas possibilidades a uma escolha superficial no final. A expansão, portanto, está ligada à tentativa de representar percursos diferentes e suas consequências. O número de cenas é um resultado dessa decisão de design; não é, isoladamente, uma medida de profundidade ou qualidade narrativa.

## Como executar

### Requisitos

- **JDK 21**, com `java` e `javac` disponíveis.
- **Maven** instalado e configurado para usar esse JDK.
- Acesso à internet na primeira execução para baixar as dependências do Maven.
- Ambiente gráfico para a versão JavaFX; terminal interativo para a versão JLine.

O Maven resolve JavaFX, Gson, JLine e JUnit pelo `pom.xml`. Não é necessário instalar um SDK JavaFX separado para executar pelo plugin configurado no projeto. O Scene Builder é opcional e serve para editar FXML.

Confira o ambiente:

```bash
java -version
javac -version
mvn -version
```

Verifique especialmente o Java informado pelo **Maven**: ele também precisa ser o 21. A revisão de referência utilizou JDK **21.0.13** e Maven **3.9.9**.

### Interface gráfica — Fase 3

```bash
git clone --branch main --single-branch https://github.com/StheffannyNAlves/Forkeazando.git
cd Forkeazando
mvn javafx:run
```

Se já possui uma cópia desta versão, execute `mvn javafx:run` na pasta que contém o `pom.xml`.

O ponto de entrada gráfico é [`ForkeazandoApp`](src/main/java/br/uefs/forkeazando/view/javafx/ForkeazandoApp.java). A janela abre em **1280 × 760**, permite redimensionamento e define um mínimo de **960 × 620**. Telas e textos extensos usam rolagem.

### Interface de terminal

Em Linux ou outro ambiente com Bash:

```bash
chmod +x rodar.sh
./rodar.sh
```

O script compila o projeto, gera o classpath em `cp.txt` e inicia `br.uefs.forkeazando.Main`. Use um terminal real, preferencialmente com cores de 24 bits; o console de execução de uma IDE pode não fornecer os recursos necessários. A aplicação detecta um terminal do tipo `dumb` e informa essa limitação.

Para exibir apenas os quadros finais das animações do **terminal**:

```bash
FORKEAZANDO_SEM_ANIMACAO=1 ./rodar.sh
```

Essa variável é lida pelo animador de terminal; ela não constitui uma opção global para desativar os efeitos JavaFX.

### Compilar, testar e gerar o JAR

```bash
mvn clean test
mvn package
```

O Maven Shade produz `target/forkeazando.jar`. O manifesto desse JAR aponta para a **interface de terminal**:

```bash
java -jar target/forkeazando.jar
```

Para abrir a interface gráfica, continue usando `mvn javafx:run`. O JAR atual não é um instalador nem um pacote autossuficiente de distribuição JavaFX.

Para diagnóstico e dificuldades comuns, consulte a [documentação de execução](DOCUMENTACAO.md#dificuldades-comuns).

## Arquitetura e manutenção

O projeto utiliza Java 21, JavaFX, Maven, Gson, JLine e JUnit. O núcleo de regras é compartilhado entre as interfaces. Consulte [arquitetura e padrões](DOCUMENTACAO.md#arquitetura-e-padrões), [estrutura](DOCUMENTACAO.md#tecnologias-e-estrutura) e [manutenção do roteiro](DOCUMENTACAO.md#roteiro-em-json-e-manutenção).

## Testes e validação

```bash
mvn clean test
# Linux com Xvfb instalado, incluindo testes gráficos
xvfb-run -a mvn clean test
```

O registro de 22/11/2026 informa 512 testes em 63 suítes, sem falhas, erros ou testes ignorados. Trata-se de uma execução histórica, não de uma nova execução nesta revisão documental. A exploração dinâmica tem limites explícitos e não cobre todas as combinações possíveis.

[Resultados completos e limitações](DOCUMENTACAO.md#registro-consolidado-da-validação-mais-recente) · [GitHub Actions](.github/workflows/tests.yml) · [Estado da entrega](DOCUMENTACAO.md#estado-da-entrega-e-evoluções-futuras)

## Autoria, créditos e transparência

**Autoria e manutenção atual:** Stheffanny Nascimento Alves.

**Contexto acadêmico:** Engenharia de Computação, MI-Programação (EXA863), Universidade Estadual de Feira de Santana — UEFS, metodologia PBL.

**Autoria do desenvolvimento:** Stheffanny Nascimento Alves. A participação em atividades acadêmicas ou a menção nominal em documentos anteriores não deve ser confundida com autoria de código ou contribuição técnica ao projeto.

### Uso de inteligência artificial

Recursos artísticos e animações contaram com apoio de inteligência artificial generativa, conforme autorização comunicada pelo professor durante a sessão tutorial. A evolução também utilizou assistência de IA em atividades de revisão, documentação e refinamento técnico. As alterações precisam ser compreendidas, revisadas e validadas por quem mantém o projeto.

A utilização dessas ferramentas não substitui a identificação do que foi implementado e testado. Este README distingue funcionalidades presentes, resultados registrados e verificações ainda pendentes.

### Recursos e licença

O **código-fonte autoral** sobre o qual a mantenedora tem direitos suficientes está disponível sob a [MIT License](LICENSE), que permite reutilização e modificação, inclusive comercial, com preservação do aviso de direitos autorais e da licença.

**Roteiro, diálogos, personagens, ilustrações, sprites, animações, áudio e materiais de terceiros não são automaticamente abrangidos pela MIT.** O uso de cada material depende de sua titularidade e das autorizações específicas. A existência de uma referência histórica a outra pessoa não significa que ela tenha contribuído para o código.

O repositório reúne arte procedural em Java, imagens PNG e a trilha `8_bit_ice_cave_lofi.wav`. A origem e as condições de uso de recursos externos devem ser confirmadas individualmente. Consulte [Direitos de uso e materiais](COPYRIGHT_AND_ASSETS.md) para detalhes de escopo e limitações.

### Manutenção e contribuições

Mudanças devem preservar os nomes públicos **Tiana/Miles**, o significado das decisões, a integridade dos dados e a separação de responsabilidades. Em alterações de roteiro, registre o efeito sobre IDs e compatibilidade; em alterações visuais, descreva o que foi executado e realmente inspecionado.

Para relatar um problema, inclua a revisão utilizada, comando de execução, sistema, resolução da janela e passos para reproduzir. Um save de reprodução deve ser uma cópia, sem dados pessoais que não sejam necessários ao problema.

As decisões e os resultados de cada etapa permanecem verificáveis no [histórico do repositório](https://github.com/StheffannyNAlves/Forkeazando/commits/main/).

## Documentação completa

[DOCUMENTACAO.md](DOCUMENTACAO.md) preserva o registro detalhado de narrativa, funcionalidades, arquitetura, testes, decisões, versões e limitações.
