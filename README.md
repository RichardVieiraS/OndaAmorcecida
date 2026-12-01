# PINN para estimação de parâmetros: onda amortecida 1D

Projeto 2 da disciplina IC907/CV970 (FECFAU/Unicamp, 2º semestre de 2026).

Uma PINN (*Physics-Informed Neural Network*) estima os parâmetros $c$ (amortecimento) e $v$
(velocidade da onda) da equação

$$\partial_{tt}u + c\,\partial_t u = v^2\,\partial_{xx}u$$

a partir de observações ruidosas de uma corda fixa–livre. Os valores verdadeiros são $c^*=0{,}5$ e
$v^*=2{,}0$, e há dois níveis de ruído: $\sigma=0{,}02$ e $\sigma=0{,}10$.

**Grupo:** Marcio da Costa do Nascimento, Priscila de Oliveira Ferrer Stehling e Richard Augusto
Vieira da Silva.

## Notebook principal: `notebooks/Teste_34.ipynb`

**O notebook a executar e avaliar é o `notebooks/Teste_34.ipynb`.** Ele tem a configuração final
do projeto, que foi a apresentada: rede $3\times100$ com ativação seno, 8000 épocas de Adam seguidas
de L-BFGS, 1500 pontos de colocação, 750 observações e janela de 15 s.

Os outros notebooks da pasta `notebooks/` são os testes intermediários que levaram a essa
configuração. Ficam no repositório só como registro e **podem ser ignorados**.

## Conteúdo

| Caminho | O que é |
| :--- | :--- |
| `relatorio.pdf` | Relatório final do projeto. |
| `slides.pdf` | Slides da apresentação. |
| `notebooks/Teste_34.ipynb` | **Notebook principal, com a configuração final.** |
| `notebooks/Teste_XX.ipynb` | Testes intermediários, mantidos só como registro e dispensáveis. Cada um varia um hiperparâmetro em relação à base (`Teste_02`). |
| `arquivos_complementares/Testes.xlsx` | Planilha com a configuração e o resultado de todos os testes. |
| `requirements.txt` | Bibliotecas necessárias: `numpy`, `matplotlib`, `torch` e `ipykernel`. |

Cada notebook gera os próprios dados sintéticos e não lê nenhum arquivo externo. Eles já estão
salvos **com as saídas** (tabelas e gráficos), então dá para ver os resultados só abrindo o
notebook no VS Code, sem executar nada.

## Como executar (macOS + VS Code)

Você precisa de:

- **VS Code** com as extensões **Python** e **Jupyter** (as mesmas usadas para abrir notebooks);
- **Python 3.10 ou mais novo**. Para conferir, rode `python3 --version` no Terminal. Se não tiver,
  instale pelo [python.org/downloads](https://www.python.org/downloads/).

### 1. Baixar o projeto

Use uma das opções:

- **Com git:**

  ```bash
  git clone https://github.com/RichardVieiraS/OndaAmorcecida.git
  ```

- **Sem git:** nesta página do GitHub, clique em **Code → Download ZIP** e descompacte o arquivo.

### 2. Abrir a pasta no VS Code

Use **File → Open Folder...** e escolha a pasta do projeto, a que contém este `README.md`. Ela se
chama `OndaAmorcecida` se você usou o `git clone`, ou `OndaAmorcecida-main` se baixou o ZIP.

> Abra a **pasta**, não só o notebook. É assim que o VS Code encontra o ambiente criado no passo 3.

### 3. Criar o ambiente e instalar as bibliotecas (só na primeira vez)

No VS Code, abra **Terminal → New Terminal**. O terminal já abre na pasta do projeto. Rode os dois
comandos:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

O primeiro cria um ambiente Python isolado na pasta `.venv`. O segundo instala as bibliotecas e
leva alguns minutos, porque o PyTorch tem algumas centenas de MB.

<details>
<summary>Comandos equivalentes no Windows (PowerShell)</summary>

```powershell
py -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

No Windows, instale o Python pelo python.org e marque **"Add python.exe to PATH"** no instalador.
</details>

### 4. Executar o notebook

1. Abra `notebooks/Teste_34.ipynb`.
2. Clique em **Select Kernel** (canto superior direito) → **Python Environments...** → **`.venv`**.
3. Clique em **Run All**.

O primeiro bloco imprime `Rodando na CPU`, e isso é o esperado num Mac. O código usa GPU só se
houver uma placa NVIDIA (CUDA).

### Tempo de execução e resultados

- Os resultados salvos nos notebooks foram obtidos em GPU (NVIDIA RTX 3080 ou Tesla T4 do Colab),
  com cerca de 1,5 min por treino.
- **Em CPU é bem mais lento.** O `Teste_34` treina 3 modelos (ruído baixo, ruído alto e só Adam) e
  leva **da ordem de 20 a 40 minutos**.
- Os valores estimados de $c$ e $v$ podem diferir um pouco dos salvos, porque GPU e CPU fazem as
  contas em ordem diferente. A conclusão não muda.

## Se algo der errado

- **O `.venv` não aparece na lista de kernels:** use `Cmd+Shift+P` → **Python: Select
  Interpreter** → **Enter interpreter path...** e informe `.venv/bin/python`. Depois selecione o
  kernel de novo.
- **O VS Code pede para instalar o `ipykernel`:** clique em **Install**.
- **`No matching distribution found for torch` em Mac com processador Intel:** o PyTorch não
  publica mais versões novas para Mac Intel. Apague a pasta `.venv`, instale o **Python 3.12** e
  refaça o passo 3 com estes comandos:

  ```bash
  python3.12 -m venv .venv
  .venv/bin/python -m pip install -r requirements.txt "numpy<2"
  ```

## Se nada der certo: Google Colab

O projeto também pode ser executado no navegador, pelo Google Colab, sem instalar nada:

**https://colab.research.google.com/drive/17uCO3Xqoo__V5vAHtf1VTlZau4PJiE8L**

Abra o link, que já leva direto ao notebook no Colab, e use **Ambiente de execução → Executar
tudo**. Para ficar mais rápido, antes ative a GPU em **Ambiente de execução → Alterar o tipo de
ambiente de execução → GPU T4**.
