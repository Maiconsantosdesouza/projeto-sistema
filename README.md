# projeto-sistema

Projetos de análise de dados em Python, incluindo limpeza, visualização e interpretação de informações.

# projeto-sistema

Projeto de análise de dados em Python, incluindo limpeza, visualização e interpretação de informações.

## Tecnologias utilizadas  
- Python  
- Streamlit  
- Pandas  
- NumPy  
- Plotly  
- Selenium  
- BeautifulSoup  

## Descrição  
Este projeto consiste em uma aplicação para análise e monitoramento de dados com atualização automática, utilizando Streamlit para a interface e bibliotecas de análise e automação como Pandas, NumPy, Plotly e Selenium. O sistema realiza a coleta, tratamento e visualização de dados, facilitando a interpretação e tomada de decisões.

## Funcionalidades  
- Configuração da página com título e layout personalizado  
- Atualização automática dos dados a cada 5 horas  
- Coleta e processamento de dados via web scraping e automação com Selenium  
- Visualização interativa dos dados com gráficos dinâmicos  

## Como executar  
1. Clone o repositório  
2. Instale as dependências:  
```bash
pip install -r requirements.txt




import streamlit as st
import pandas as pd
import numpy as np
import plotly.express as px
import plotly.graph_objects as go
import os, time
from datetime import datetime, timedelta
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.common.exceptions import StaleElementReferenceException, TimeoutException
from bs4 import BeautifulSoup
from streamlit_autorefresh import st_autorefresh

st.set_page_config(page_title="Indicador de Lead Time", layout="wide")
st_autorefresh(interval=1000 * 60 * 5, key="datarefresh")

imagem_filename = r"C:\Users\brsma2201\Documents\Maicon\indicador\Carrefour_colorido_horizontal.png"
if os.path.exists(imagem_filename):
    st.image(imagem_filename, width=200)

st.title("📦 Indicador Lead Time - Planejado x Executado")

st.sidebar.markdown("🗓️ *Calendário*")
data_inicial_input = st.sidebar.date_input("Data Inicial", value=datetime.today().date())
data_final_input = st.sidebar.date_input("Data Final", value=datetime.today().date() + timedelta(days=1))
if data_final_input < data_inicial_input:
    st.sidebar.error("Data Final não pode ser anterior à Data Inicial")
    st.stop()

data_inicial = data_inicial_input.strftime("%Y-%m-%d")
data_final = data_final_input.strftime("%Y-%m-%d")

st.markdown(f"📅 *Data planejada:* {data_inicial_input:%d/%m/%Y} até {data_final_input:%d/%m/%Y}")

def iniciar_navegador():
    options = webdriver.ChromeOptions()
    options.add_argument("--headless=new")
    options.add_argument("--disable-gpu")
    options.add_argument("--window-size=1920,1080")
    service = Service(r"C:\DRIVERS\chromedriver-win64\chromedriver-win64\chromedriver.exe")
    return webdriver.Chrome(service=service, options=options)

def carregar_pagina(navegador, url, data_inicial, data_final):
    navegador.get(url)
    try:
        campo_dti = WebDriverWait(navegador, 20).until(EC.presence_of_element_located((By.ID, "dti")))
        campo_dtf = WebDriverWait(navegador, 20).until(EC.presence_of_element_located((By.ID, "dtf")))
        navegador.execute_script("arguments[0].value = arguments[1];", campo_dti, data_inicial)
        navegador.execute_script("arguments[0].value = arguments[1];", campo_dtf, data_final)
        botao = WebDriverWait(navegador, 20).until(
            EC.element_to_be_clickable((By.XPATH, '//input[@value="Pesquisar"]'))
        )
        navegador.execute_script("arguments[0].scrollIntoView(true);", botao)
        for _ in range(3):
            try:
                botao.click()
                break
            except StaleElementReferenceException:
                time.sleep(1)
        WebDriverWait(navegador, 30).until(EC.presence_of_element_located((By.TAG_NAME, "table")))
    except TimeoutException:
        raise TimeoutException(f"Falha ao carregar dados em {url}")


def extrair_tabela_com_paginacao(navegador):
    dfs = []
    pagina_atual = 1

    while True:
        soup = BeautifulSoup(navegador.page_source, "html.parser")
        tabela = soup.find("table")
        if tabela is None:
            break

        headers = [th.get_text(strip=True) for th in tabela.find_all("th")]
        linhas = [
            [td.get_text(strip=True) for td in tr.find_all("td")]
            for tr in tabela.find_all("tr")
            if tr.find_all("td")
        ]

        if linhas:
            
            for i, linha in enumerate(linhas):
                if len(linha) < len(headers):
                    linhas[i] += [""] * (len(headers) - len(linha))
                elif len(linha) > len(headers): 
                    linhas[i] = linha[:len(headers)]

            dfs.append(pd.DataFrame(linhas, columns=headers))

      
        try:
            botao_prox = navegador.find_element(By.ID, "example1_next")
            classe = botao_prox.get_attribute("class")
            if "disabled" in classe.lower():
                break
            link = botao_prox.find_element(By.TAG_NAME, "a")
            navegador.execute_script("arguments[0].click();", link)
            pagina_atual += 1
            time.sleep(2)
        except Exception as e:
            print(f"Erro ao avançar página: {e}")
            break

    if dfs:
        print(f"✅ Total de páginas extraídas: {pagina_atual}")
        return pd.concat(dfs, ignore_index=True)
    else:
        return pd.DataFrame()

def raspar_tabela(data_inicial, data_final):
    urls = [
        "http://brre1678d0060:8080/outbound/acomp/report/report_topg.php",
        "http://10.106.243.86:84/topg_web/acomp/report/report_topg.php"
    ]
    df_total = pd.DataFrame()
    for url in urls:
        navegador = iniciar_navegador()
        try:
            carregar_pagina(navegador, url, data_inicial, data_final)
            df_temp = extrair_tabela_com_paginacao(navegador)
            if not df_temp.empty:
                df_temp["FONTE"] = url
                df_total = pd.concat([df_total, df_temp], ignore_index=True)
        except Exception as e:
            st.warning(f"⚠️ Erro ao acessar {url}: {e}")
        finally:
            navegador.quit()
    return df_total

with st.spinner("🔍 Carregando dados do sistema..."):
    df = raspar_tabela(data_inicial, data_final)
    if "STATUS" in df.columns:
        df.rename(columns={"STATUS": "STATUS_SISTEMA"}, inplace=True)

df.columns = (
    df.columns
    .str.strip()
    .str.upper()
    .str.replace(" ", "", regex=False)
    .str.normalize('NFKD')
    .str.encode('ascii', errors='ignore')
    .str.decode('utf-8')
)

df = df[~df['MISSAO'].isin(['99999999', '1000'])]

def parse_data_flex(data):
    if pd.isna(data) or data == "" or data is None:
        return pd.NaT
    formatos = ["%Y-%m-%d %H:%M:%S","%Y-%m-%d %H:%M","%d/%m/%Y %H:%M:%S","%d/%m/%Y %H:%M","%d/%m/%Y","%Y/%m/%d"]
    for f in formatos:
        try:
            return datetime.strptime(str(data).strip(), f)
        except Exception:
            continue
    try:
        return pd.to_datetime(data, dayfirst=True)
    except Exception:
        return pd.NaT



col_datas = ['INI_CARREG','SAIDA','HREMDOCA','HRINICAR','HRFIMCAR','HRM51','HRSAIDA','JAN_ENTREGA']
for c in col_datas:
    if c in df.columns:
        df[c] = df[c].apply(parse_data_flex)


df['INI_CARREG'] = df['INI_CARREG'].fillna(pd.to_datetime(data_inicial_input))
df['JAN_ENTREGA'] = df['JAN_ENTREGA'].fillna(df['INI_CARREG'])


df['TEMPO_CARREGAMENTO_MIN'] = np.where(
    df['HREMDOCA'].notna() & df['HRFIMCAR'].notna(),
    (df['HRFIMCAR'] - df['HREMDOCA']).dt.total_seconds() / 60,
    np.nan
)
df['TEMPO_CARREGAMENTO_MIN'] = (
    pd.to_numeric(df['TEMPO_CARREGAMENTO_MIN'], errors='coerce')
    .round()
    .astype('Int64')
)
df['TEMPO_CARREGAMENTO_H'] = df['TEMPO_CARREGAMENTO_MIN'] / 60


df['ATRASO_MIN'] = np.where(
    df['HREMDOCA'].notna(),
    (df['HREMDOCA'] - df['INI_CARREG']).dt.total_seconds() / 60,
    np.nan
)
df['ATRASO_MIN'] = (
    pd.to_numeric(df['ATRASO_MIN'], errors='coerce')
    .clip(lower=0)
    .round()
    .astype('Int64')
)


hoje = pd.Timestamp.now()
df['TEMPO_REAL'] = np.where(
    df['HRSAIDA'].notna(),
    (df['HRSAIDA'] - df['INI_CARREG']).dt.total_seconds() / 60,
    (hoje - df['INI_CARREG']).dt.total_seconds() / 60
)
df['TEMPO_REAL'] = (
    pd.to_numeric(df['TEMPO_REAL'], errors='coerce')
    .round()
    .astype('Int64')
)

limites_setor_min = {'CDX':360,'G 1':360,'FLV':360,'FRIOS':360,'EXPRE':360,'PEIX':360}
df['LIMITE_MIN'] = (
    df['SETOR'].map(limites_setor_min)
    .fillna(360)
    .astype('Int64')
)


df['ATRASO_MIN_REAL'] = (
    (df['TEMPO_REAL'] - df['LIMITE_MIN'])
    .clip(lower=0)
    .astype('Int64')
)


df['STATUS'] = np.where(
    df['ATRASO_MIN_REAL'] > 0,
    '⛔ Atrasado',
    np.where(df['HREMDOCA'].isna(), '⏳ Aguardando doca', '✅ No prazo')
)


df['ROTA_ATRASADA'] = df.groupby('ROTA')['ATRASO_MIN_REAL'].transform(lambda x: (x > 0).any())


df['STATUS_ROTA'] = np.where(
    df['ROTA_ATRASADA'],
    '⛔ Rota atrasada',
    '✅ Rota no prazo'
)


setores = df['SETOR'].dropna().unique().tolist() if 'SETOR' in df.columns else []
setor_sel = st.sidebar.multiselect("Filtrar por Setor:", setores, default=setores)
if setor_sel:
    df = df[df['SETOR'].isin(setor_sel)].copy()
    if "G1" in setor_sel:
        df.loc[df['SETOR'] == "G1", "SETOR"] = "CDA"
    if any(s in ["FLV","FRIOS"] for s in setor_sel):
        df.loc[df['SETOR'].isin(["FLV","FRIOS"]), "SETOR"] = "PTSP"


def min_to_hhmm(minutos):
    if pd.isna(minutos):
        return ""
    minutos = int(minutos)
    horas = minutos // 60
    mins = minutos % 60
    return f"{horas:02d}:{mins:02d}"

df = df.copy()

df["TEMPO_REAL"] = df["TEMPO_REAL"].apply(min_to_hhmm)

st.subheader("🚨 Alerta de lojas com tempo de carregamento acima do limite")
top40 = df.nlargest(40, 'ATRASO_MIN_REAL')[
    ['MISSAO','LOJA','SETOR','INI_CARREG','HREMDOCA','HRINICAR','HRFIMCAR',
     'HRSAIDA','JAN_ENTREGA','TEMPO_REAL','STATUS']
]
if not top40.empty:
    st.error(f"⚠️ Top {len(top40)} operações com maior atraso real")
    st.dataframe(top40, use_container_width=True)


st.subheader("🔥 Resumo geral dos atrasos ")

bins = [0, 480, 960, 1440, 999999]  
labels = ["0–8h", "8–16h", "16–24h", "+24h"]

df['FAIXA_ATRASO'] = pd.cut(
    df['ATRASO_MIN_REAL'],
    bins=bins,
    labels=labels,
    right=False
)


df_atrasados_faixa = df[df['ATRASO_MIN_REAL'] > 0].copy()

if df_atrasados_faixa.empty:
    st.info("✔ Nenhuma loja com atraso real para gerar mapa de calor.")
else:
    resumo_setor = (
        df_atrasados_faixa
        .groupby(['SETOR','FAIXA_ATRASO'])['LOJA']
        .nunique()
        .reset_index()
        .rename(columns={'LOJA':'QTD_LOJAS'})
    )

    tabela_heatmap = resumo_setor.pivot(
        index="SETOR",
        columns="FAIXA_ATRASO",
        values="QTD_LOJAS"
    ).fillna(0)

    tabela_heatmap = tabela_heatmap.sort_index()

    
    fig_heatmap = px.imshow(
        tabela_heatmap,
        text_auto=True,
        aspect="auto",
        color_continuous_scale="Reds",
        labels=dict(color="Qtd Lojas"),
        title="Mapa geral dos atrasos"
    )

    st.plotly_chart(fig_heatmap, use_container_width='stretch')

df_grafico = df[df['LOJA'].isin(top40['LOJA'].unique())].copy()
st.subheader('📊 STATUS DAS ETAPAS POR CARREGAMENTO')
limite_etapa = st.sidebar.number_input('Limite por etapa (min)', 0, 180, 30, key='limite_etapa')

etapa = ['INI_CARREG','HREMDOCA','HRINICAR','HRFIMCAR','HRM51','HRSAIDA','JAN_ENTREGA']
exist = [e for e in etapa if e in df_grafico.columns]

df_grafico['INI_CARREG'] = pd.to_datetime(df_grafico['INI_CARREG'], errors='coerce')

id_vars = ['LOJA']
if 'INI_CARREG' in df_grafico.columns:
    id_vars.append('INI_CARREG')

melt = df_grafico.melt(
    id_vars=id_vars,
    value_vars=exist,
    var_name='Etapa',
    value_name='Horario'
).dropna(subset=['Horario'])

melt['Horario'] = pd.to_datetime(melt['Horario'], errors='coerce')
melt['Minutos'] = (melt['Horario'] - melt['INI_CARREG']).dt.total_seconds() / 60

def cor_etapa(etapa, minutos, limite=limite_etapa):
    if etapa in ['INI_CARREG', 'JAN_ENTREGA']:
        return 'lightgray'
    elif etapa in ['HREMDOCA', 'HRSAIDA']:
        if minutos < 0:
            return 'yellow'
        elif minutos > limite:
            return 'red'
        else:
            return 'green'
    else:
        return 'lightgreen'

melt['Cor'] = [cor_etapa(et, m) for et, m in zip(melt['Etapa'], melt['Minutos'])]

fig = go.Figure()
for etapa in exist:
    sub = melt[melt['Etapa'] == etapa]
    fig.add_trace(go.Scatter(
        x=[etapa] * len(sub),
        y=sub['LOJA'],
        mode='markers+text',
        text=sub['Horario'].dt.strftime('%d/%m %H:%M'),
        textposition='top center',
        marker=dict(size=10, color=sub['Cor'], line=dict(width=1, color='black')),
        customdata=sub['Minutos'],
        hovertemplate='<b>Etapa:</b> %{x}<br><b>Loja:</b> %{y}<br><b>Horário:</b> %{text}<br><b>Δ (min):</b> %{customdata:.0f}<extra></extra>',
        showlegend=False
    ))

cores = [('green', 'No prazo'), ('yellow', 'Antecipado'), ('red', 'Atraso'),
         ('lightgreen', 'Executando'), ('lightgray', 'Fixas')]

for c, n in cores:
    fig.add_trace(go.Scatter(x=[None], y=[None], mode='markers',
                             marker=dict(size=20, color=c, line=dict(width=1, color='black')), name=n))

fig.update_layout(
    xaxis_title='',
    yaxis_title='Top 20',
    xaxis=dict(tickangle=-45, automargin=True),
    yaxis=dict(automargin=True),
    height=550,
    margin=dict(l=20, r=20, t=60, b=20),
    legend=dict(orientation="h", yanchor="bottom", y=1.05, xanchor="center", x=0.5)
)

st.plotly_chart(fig, use_container_width=True)

if {'SETOR','STATUS','FONTE','STATUS_SISTEMA','ROTA'}.issubset(df.columns) and not df.empty:

    cores_status = {
        "Aguard. Placa": "orange",
        "Planejado": "blue",
        "Saida": "green",
        "Parado": "red",
        "Em_viagem": "purple"
    }

    mapeamento_status = {
        "Aguardando": "Aguard. Placa",
        #"Em doca": "Em_doca",
        "Aguard Placa": "Aguard. Placa",
        "Previsto": "Planejado",
        "Planejado": "Planejado",
        "Saida": "Saida",
        "Saindo": "Saida",
        "Finalizado": "Saida",
        "Parado": "Parado",
        "Em_viagem": "Em_Viagem"
    }

    df["STATUS_SISTEMA"] = df["STATUS_SISTEMA"].replace(mapeamento_status)

    ordem_status =  ["Planejado", "Aguard.placa", "Parado", "Saida", "Em_Viagem"]
    df["STATUS_SISTEMA"] = pd.Categorical(
        df["STATUS_SISTEMA"],
        categories=ordem_status,
        ordered=True
    )

    fontes = df['FONTE'].unique()

    if len(fontes) < 2:
        st.warning("⚠️ Apenas um link retornou dados.")
    else:
        col1, col2 = st.columns([1,1])

        with col1:
            fonte1 = fontes[0]
            st.markdown(f"### 📶 STATUS DE CARREGAMENTO UL_CDA")

            df1 = df[df['FONTE'] == fonte1]
            df_status1 = df1.groupby(['SETOR','STATUS_SISTEMA'])['ROTA'] \
                             .count().reset_index().rename(columns={'ROTA': 'QTD'})

            fig1 = px.pie(
                df_status1,
                names='STATUS_SISTEMA',
                values='QTD',
                title="",
                hole=0.35,
                color='STATUS_SISTEMA',
                color_discrete_map=cores_status  
            )
            fig1.update_traces(textinfo='value+label')
            st.plotly_chart(fig1, use_container_width=True)

        
        with col2:
            fonte2 = fontes[1]
            st.markdown(f"### 📶 STATUS DE CARREGAMENTO UL_PTSP")

            df2 = df[df['FONTE'] == fonte2]
            df_status2 = df2.groupby(['SETOR','STATUS_SISTEMA'])['ROTA'] \
                             .count().reset_index().rename(columns={'ROTA': 'QTD'})

            fig2 = px.pie(
                df_status2,
                names='STATUS_SISTEMA',
                values='QTD',
                title="",
                hole=0.35,
                color='STATUS_SISTEMA',
                color_discrete_map=cores_status  
            )
            fig2.update_traces(textinfo='value+label')
            st.plotly_chart(fig2, use_container_width=True)
