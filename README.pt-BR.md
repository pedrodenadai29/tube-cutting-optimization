# Alocador de Cortes de Tubos

![Python](https://img.shields.io/badge/Python-16324F?style=flat-square) ![PDF](https://img.shields.io/badge/PDF-096B66?style=flat-square)

**Demonstração:** Ferramenta Python de linha de comando para alocação de cortes e geração local de PDF.

[English](README.md) · [GitHub Actions](https://github.com/pedrodenadai29/tube-cutting-optimization/actions)

Aplicação de linha de comando em Python para organizar cortes de tubos de diferentes comprimentos e matérias-primas, distribuir os cortes em tubos disponíveis e gerar um relatório PDF de aproveitamento e desperdício.

## Demonstração visual

![Relatório PDF com três cortes em um tubo de 6.000 mm](docs/demo-preview.jpg)

O PDF gerado distribui cortes de 2.500, 2.000 e 1.000 mm em um tubo de 6.000 mm. Os 500 mm restantes equivalem a 0,49 kg para o material de exemplo, sem descontar a largura de corte da serra.

## Exemplo ilustrativo

O aproveitamento depende do comprimento e da matéria-prima. Para uma barra de 6.000 mm, considere cortes de 2.500, 2.000 e 1.000 mm, sem descontar a serra.

| Situação | Como interpretar |
| --- | --- |
| Três cortes do mesmo material | Somam 5.500 mm. Sobram 500 mm na barra. |
| O corte de 1.000 mm exige outro material | A primeira barra fica com 1.500 mm de sobra. O terceiro corte precisa de outra barra compatível. |

## Como interpretar um plano de corte?

1. Informe em milímetros os comprimentos disponíveis e, para cada corte, a medida, a quantidade e o código da matéria-prima.
2. O programa distribui os cortes em sequência e mantém um único material por tubo. No PDF, confira os cortes atribuídos a cada barra e a sobra individual.
3. Compare as sobras por material. Barras com a mesma sobra em milímetros podem gerar pesos diferentes. Verifique a largura de corte da serra e as perdas de preparação antes de fabricar.

## Fluxo de trabalho

```mermaid
flowchart TD
    A["Comprimentos"] --> D["Alocação"]
    B["Cortes"] --> D
    C["Material"] --> D
    D --> E["Sobra em mm"]
    E --> F["Peso estimado"]
    E --> G["PDF"]
    F --> G
```

**Para explorar o código** · [Corte-de-Tubos.py](Corte-de-Tubos.py)

## Funcionalidades

- Cadastro manual dos comprimentos de tubos disponíveis, em milímetros.
- Entrada manual dos comprimentos de corte e respectivas quantidades.
- Seleção da matéria-prima para cada corte a partir de um cadastro de códigos e pesos específicos por milímetro.
- Alocação de cortes em tubos, mantendo uma única matéria-prima por tubo.
- Cálculo das sobras em milímetros e estimativa do peso desperdiçado por matéria-prima.
- Geração de relatório PDF com os tubos utilizados, cortes alocados e desperdícios.

## Como funciona

1. Informe os comprimentos dos tubos que podem ser utilizados.
2. Informe cada comprimento de corte e sua quantidade.
3. Selecione o código da matéria-prima correspondente. O cadastro de códigos e pesos está definido no dicionário `materia_prima_pesos` dentro do script.
4. O programa agrupa os cortes por comprimento e código de matéria-prima, mesmo quando códigos distintos têm pesos específicos iguais, e realiza a alocação sequencial.
5. Ao final, gera o relatório PDF no diretório de execução.

**Importante:** a implementação atual utiliza uma heurística sequencial de alocação. Ela não comprova uma solução matematicamente ótima nem garante o menor desperdício global para qualquer conjunto de entradas. O resultado deve ser revisado antes de ser usado como plano definitivo de produção.

## Arquivos

| Arquivo | Descrição |
| --- | --- |
| `Corte-de-Tubos.py` | Script principal de entrada, alocação e geração do PDF. |
| `Tubos-para-Cortar.xlsx` | Planilha de referência para organizar os dados antes de digitá-los no programa. Não é importada automaticamente pelo script. |

## Requisitos

- Python 3.8 ou superior.
- Biblioteca `fpdf`.

Instale a dependência:

~~~bash
python -m pip install -r requirements.txt
~~~

## Executar

Abra o terminal na pasta do projeto e execute:

~~~bash
python Corte-de-Tubos.py
~~~

O programa solicitará os comprimentos dos tubos, os cortes, as quantidades e as matérias-primas. Pressione Enter em um campo de comprimento para encerrar a respectiva entrada.

## Saída

O PDF é salvo no diretório de trabalho com o padrão `Relatório_Corte_Tubos_DD-MM-YYYY.pdf`. O relatório apresenta a distribuição dos cortes, as sobras por matéria-prima em milímetros e o peso estimado do material desperdiçado em quilogramas.




## Parâmetros e limitações

- Os códigos de matéria-prima e seus pesos por milímetro estão cadastrados diretamente em `materia_prima_pesos`; novos materiais exigem atualização desse dicionário.
- Os comprimentos são tratados como valores inteiros em milímetros. Os comprimentos informados representam opções de tubo reutilizadas pelo algoritmo; não existe controle de estoque por quantidade de barras.
- Se a matéria-prima não for informada, o relatório registra `Não especificado`; a sobra em comprimento é contabilizada, mas não há estimativa de peso para esse grupo (contribuição de zero para o total estimado).
- A planilha XLSX é apenas material de apoio: a versão atual não importa os dados diretamente do Excel.
- O algoritmo não apresenta um parâmetro configurável para largura de serra (kerf), preparação ou outras perdas de processo. Esses fatores devem ser considerados separadamente antes de liberar um plano de corte para produção.

## Publicação segura

Os arquivos de entrada incluídos nesta versão contêm somente exemplos sintéticos. Imagens, PDFs e planilhas operacionais anteriores foram retirados da árvore atual. Gráficos e relatórios podem ser gerados localmente com os exemplos. Dados reais devem ficar em pasta local ignorada pelo Git. A remoção da versão atual **não remove cópias dos commits antigos**; a auditoria de histórico registra essa pendência separadamente.
