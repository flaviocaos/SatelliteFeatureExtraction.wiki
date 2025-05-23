Welcome to the SatelliteFeatureExtraction wiki!

# 🛰️ **SatelliteFeatureExtraction**

Bem-vindo ao projeto **SatelliteFeatureExtraction**. Este projeto open source tem como objetivo realizar classificação de uso e cobertura da terra utilizando imagens Sentinel-2, processamento de dados geoespaciais e machine learning.

## 🚀 **Funcionalidades principais**
- Processamento de imagens Sentinel-2
- Cálculo de NDVI
- Treinamento de modelo Random Forest
- Classificação supervisionada
- Exportação de mapas raster e gráficos
- Pipeline automatizado com GitHub Actions

## 🔗 **Links úteis**
- [Repositório no GitHub](https://github.com/flaviocaos/SatelliteFeatureExtraction)
- [Licença MIT](../LICENSE)

# ⚙️ **Instalação**

## ✅ Pré-requisitos
- Python 3.10 ou superior
- Git instalado

## 🚀 Passos para instalação
1. Clone o repositório:
```bash
git clone https://github.com/flaviocaos/SatelliteFeatureExtraction.git
cd SatelliteFeatureExtraction
```

2. Crie um ambiente virtual (opcional, mas recomendado):
```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate    # Windows
```
3. Instale as dependências:
```bash
pip install -r requirements.txt
```

4. Execute o pipeline:
```bash
python main.py
```

Ou utilize o notebook:
```bash
jupyter notebook LandCover_Classification.ipynb

```## ## ## # ## ### 
# 🚀 **Uso do Projeto**

## ✔️ Executar via script (pipeline)
- Rode `main.py` para executar todo o pipeline de classificação.

## ✔️ Executar via notebook
- Abra `LandCover_Classification.ipynb` e execute célula por célula.

## 📁 Estrutura de Diretórios
```
SatelliteFeatureExtraction/
├── data/            # Dados de entrada (imagens e labels)
├── outputs/         # Saídas (rasters e gráficos)
├── src/             # Módulos Python
├── main.py          # Pipeline executável
├── requirements.txt # Dependências
├── README.md        # Documentação principal
└── .gitignore
```
# 📜 **Documentação Técnica**

## 📦 Módulos principais
- `src/preprocessing.py`: Leitura e pré-processamento das imagens.
- `src/model.py`: Treinamento e classificação usando Random Forest.
- `src/export.py`: Exportação dos resultados em formato raster.
- `src/visualization.py`: Plotagem dos mapas de classificação.

## 🔄 Pipeline de execução
1. Carrega imagem Sentinel-2.
2. Calcula NDVI.
3. Normaliza bandas espectrais.
4. Treina modelo Random Forest.
5. Classifica imagem completa.
6. Exporta raster classificado e gera mapa.

# 🛠️ **Contribuindo**

## 🚀 Como contribuir
1. Faça um fork do repositório.
2. Crie uma branch:
```bash
git checkout -b feature/sua-funcionalidade
```
3. Commit suas alterações:
```bash
git commit -m "Descrição clara da mudança"
```
4. Push para sua branch:
```bash
git push origin feature/sua-funcionalidade
```
5. Abra um Pull Request.

## ✔️ Boas práticas
- Commits claros.
- Seguir PEP8.
- Abrir issues para discutir funcionalidades.

# 🔥 **Roadmap**

## ✅ Funcionalidades atuais
- Processamento de imagens
- Classificação NDVI
- Random Forest para classificação
- Exportação de mapas

## 🚀 Melhorias futuras
- Implementar outros índices espectrais (NDWI, NDBI)
- Interface web para visualização dos mapas
- Suporte a outros sensores (Landsat, CBERS)
- Dockerização do projeto

# ❓ FAQ

## 🔸 O que é necessário para rodar o projeto?
- Python, bibliotecas do `requirements.txt` e dados de imagem.

## 🔸 Posso usar outros sensores além de Sentinel-2?
- Por enquanto não, mas está no roadmap.

## 🔸 Posso contribuir?
- Sim! Veja [Contribuindo](./Contribuindo.md).

# 🧠** Referências**

- Documentação do [Rasterio](https://rasterio.readthedocs.io/)
- Documentação do [Scikit-learn](https://scikit-learn.org/)
- Documentação do [Astah UML](https://astah.net/)
- Guias e datasets da [ESA Sentinel](https://sentinel.esa.int/web/sentinel/home)
- Open Source Best Practices no [GitHub Docs](https://docs.github.com/en)