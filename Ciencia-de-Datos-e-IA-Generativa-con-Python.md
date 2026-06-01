**# Proyecto final**

Revisar y realizar todo un estudio de un caso: Renovación de préstamo

Descripción del caso
Desde varios meses atrás una financiera ha identificado que existe una oportunidad comercial de renovar el préstamo a los clientes. Y esto resulta ser más exitosos si se llega antes que las financieras competidoras. Por ello a partir, de la información histórica de llamadas de renovación de prestamos se quiere identificar el perfil de los clientes más interesados en una renovación.

Para lograr esta labor se ha provisto a los analistas de Marketing información histórica de 2 meses de ventas vía el call e información de la entidad financiera de los clientes

Diccionario
<img width="892" height="532" alt="image" src="https://github.com/user-attachments/assets/30b02e75-e27d-4aa9-8651-62e2957807ed" />

1) Carga de datos
<html>
<body>
<!--StartFragment--><html><head></head><body><div id="output-area"><span id="output-header"> </span><div id="output-body"><div class="execute_result output-id-1"><div class="output_subarea output_html rendered_html">
  <div id="df-2d897a69-47f2-4a50-92f8-a4dafbd948a6" class="colab-df-container">
    <div>
<style scoped="">
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>

  | MES | CLIENTE | LINEA_RENOVADO | PLAZO_RENOVADO | FLAG_VENTA | USO_LINEA_TOTAL_TC_T2 | USO_TRIM_LINEA_BBVA | NR_ENTIDADES_TOTAL_T2 | DIFF_NRO_ENTIDA_TOTALES_T2_T12 | SDO_CONSUMO_T2 | ... | PConsumo_Sldo_Bco_T1 | SDO_BCO_tot_sm_pasivo_Bco_6M | EDAD | SEXO | EST_CIVIL | ANTIGUEDAD_MES | REGION | FLAG_LIMA_PROVINCIA | SUELDO_ESTIMADO | CUBRIR_DEUDA_CONSUMO_SF_RENOVA_PLD
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
201506 | 1 | 3770 | 12 | 0 | 0.000000 | 0.000000 | 1 | -1 | 271.12 | ... | 457 | 3754.333333 | 25.0 | M | S | 23.0 | LIMA NORTE | 1 | 3531.00 | 0.071915
201506 | 2 | 1300 | 6 | 0 | 0.000000 | 0.000000 | 1 | 0 | 11200.00 | ... | 11200 | 1581.333333 | 33.0 | M | S | 56.0 | LIMA ESTE | 1 | 1322.00 | 8.615380
201506 | 3 | 7800 | 36 | 0 | 0.429507 | 0.225615 | 5 | -2 | 20156.45 | ... | 4778 | 10241.000000 | 26.0 | M | S | 20.0 | LIMA MODERNA | 1 | 4234.00 | 2.584160
201506 | 4 | 6630 | 12 | 0 | 0.000000 | 0.000000 | 1 | 1 | 20485.14 | ... | 0 | 5797.333333 | 51.0 | M | S | 166.0 | NORTE | 0 | 6647.00 | 3.089760
201506 | 5 | 15497 | 36 | 1 | NaN | NaN | 1 | 0 | 1682.83 | ... | 1935 | 16755.333330 | 35.0 | M | C | 55.0 | NORTE | 0 | 2094.00 | 0.108590
201506 | 6 | 13130 | 36 | 0 | 0.207272 | 0.000000 | 2 | -2 | 5047.05 | ... | 4186 | 8725.833333 | 27.0 | M | S | 55.0 | LIMA NORTE | 1 | 2523.00 | 0.384390
201506 | 7 | 13000 | 24 | 0 | 0.439277 | 0.528205 | 2 | -1 | 9858.13 | ... | 6621 | 8193.833333 | 26.0 | M | S | 42.0 | LIMA NORTE | 1 | 4459.00 | 0.758317
201506 | 8 | 3900 | 12 | 0 | NaN | NaN | 3 | -2 | 2172.74 | ... | 1865 | 11525.750000 | 26.0 | M | S | 60.0 | LIMA SUR | 1 | 1187.66 | 0.557112
201506 | 9 | 6106 | 36 | 0 | 0.000000 | 0.000000 | 1 | 3 | 3607.29 | ... | 3624 | 1169.333333 | 24.0 | M | C | 62.0 | CENTRO | 0 | 2676.00 | 0.590777
201506 | 10 | 3900 | 12 | 0 | NaN | NaN | 1 | -1 | 1093.70 | ... | 1317 | 1828.166666 | 23.0 | F | S | 35.0 | LIMA MODERNA | 1 | 2140.25 | 0.280435


<p>10 rows × 22 columns</p>
</div>
    <div class="colab-df-buttons">

  <div class="colab-df-container">
    <button class="colab-df-convert" onclick="convertToInteractive('df-2d897a69-47f2-4a50-92f8-a4dafbd948a6')" title="Convert this dataframe to an interactive table." style="display: block;">

  <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960">
    <path d="M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z"></path>
  </svg>
    </button>

  <style>
    .colab-df-container {
      display:flex;
      gap: 12px;
    }

    .colab-df-convert {
      background-color: #E8F0FE;
      border: none;
      border-radius: 50%;
      cursor: pointer;
      display: none;
      fill: #1967D2;
      height: 32px;
      padding: 0 0 0 0;
      width: 32px;
    }

    .colab-df-convert:hover {
      background-color: #E2EBFA;
      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);
      fill: #174EA6;
    }

    .colab-df-buttons div {
      margin-bottom: 4px;
    }

    [theme=dark] .colab-df-convert {
      background-color: #3B4455;
      fill: #D2E3FC;
    }

    [theme=dark] .colab-df-convert:hover {
      background-color: #434B5C;
      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);
      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));
      fill: #FFFFFF;
    }
  </style>

    <script type="">
      const buttonEl =
        document.querySelector('#df-2d897a69-47f2-4a50-92f8-a4dafbd948a6 button.colab-df-convert');
      buttonEl.style.display =
        google.colab.kernel.accessAllowed ? 'block' : 'none';

      async function convertToInteractive(key) {
        const element = document.querySelector('#df-2d897a69-47f2-4a50-92f8-a4dafbd948a6');
        const dataTable =
          await google.colab.kernel.invokeFunction('convertToInteractive',
                                                    [key], {});
        if (!dataTable) return;

        const docLinkHtml = 'Like what you see? Visit the ' +
          '<a target="_blank" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'
          + ' to learn more about interactive tables.';
        element.innerHTML = '';
        dataTable['output_type'] = 'display_data';
        await google.colab.output.renderOutput(dataTable, element);
        const docLink = document.createElement('div');
        docLink.innerHTML = docLinkHtml;
        element.appendChild(docLink);
      }
    </script>
  </div>


    </div>
  </div>
</div></div></div><span id="output-footer"></span></div></body></html><!--EndFragment-->
</body>
</html>

2) Exploración de Datos
Checklist mínimo:

* Tamaño
* Columnas
* Target (balance / proporción)
* Tipos de datos
* Resumen estadístico
* Nulos / Duplicados

#Tamaño de mi dataframe
df.shape : (87556, 22)

#Columnas
df.columns.tolist()
['MES',
 'CLIENTE',
 'LINEA_RENOVADO',
 'PLAZO_RENOVADO',
 'FLAG_VENTA',
 'USO_LINEA_TOTAL_TC_T2',
 'USO_TRIM_LINEA_BBVA',
 'NR_ENTIDADES_TOTAL_T2',
 'DIFF_NRO_ENTIDA_TOTALES_T2_T12',
 'SDO_CONSUMO_T2',
 'RESENCIA_OFERTA_PLD_RENOVADO',
 'Ahorro_Sldo_Bco_T1',
 'PConsumo_Sldo_Bco_T1',
 'SDO_BCO_tot_sm_pasivo_Bco_6M',
 'EDAD',
 'SEXO',
 'EST_CIVIL',
 'ANTIGUEDAD_MES',
 'REGION',
 'FLAG_LIMA_PROVINCIA',
 'SUELDO_ESTIMADO',
 'CUBRIR_DEUDA_CONSUMO_SF_RENOVA_PLD']

#Renombro algunas columnas para un mejor entendimiento
df.rename(columns={'LINEA_RENOVADO':'Linea_Renovado','PLAZO_RENOVADO':'Plazo_Renovado', 'USO_LINEA_TOTAL_TC_T2':'Uso_Linea',
                   'USO_TRIM_LINEA_BBVA':'Uso_TrimLinea','NR_ENTIDADES_TOTAL_T2':'Nro_Entidades',
                   'DIFF_NRO_ENTIDA_TOTALES_T2_T12':'Dif_Entidades','SDO_CONSUMO_T2':'Saldo_Consumo',
                   'RESENCIA_OFERTA_PLD_RENOVADO':'Meses_oferta','Ahorro_Sldo_Bco_T1':'Ahorro',
                   'PConsumo_Sldo_Bco_T1':'Prestamo_vigente','SDO_BCO_tot_sm_pasivo_Bco_6M':'Promed_6Mdeuda',
                   'FLAG_LIMA_PROVINCIA':'Flag_LimProv',
                   'CUBRIR_DEUDA_CONSUMO_SF_RENOVA_PLD':'Deuda_Cubierta%'}, inplace=True)
df.columns.tolist()

['MES',
 'CLIENTE',
 'Linea_Renovado',
 'Plazo_Renovado',
 'FLAG_VENTA',
 'Uso_Linea',
 'Uso_TrimLinea',
 'Nro_Entidades',
 'Dif_Entidades',
 'Saldo_Consumo',
 'Meses_oferta',
 'Ahorro',
 'Prestamo_vigente',
 'Promed_6Mdeuda',
 'EDAD',
 'SEXO',
 'EST_CIVIL',
 'ANTIGUEDAD_MES',
 'REGION',
 'Flag_LimProv',
 'SUELDO_ESTIMADO',
 'Deuda_Cubierta%']

df
<html>
<body>
<!--StartFragment--><html><head></head><body><div id="output-area"><span id="output-header"> </span><div id="output-body"><div class="execute_result output-id-1"><div class="output_subarea output_html rendered_html">
  <div id="df-e6d01938-ce35-416d-8fc2-75f31e5e9618" class="colab-df-container">
    <div>
<style scoped="">
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>

  | MES | CLIENTE | Linea_Renovado | Plazo_Renovado | FLAG_VENTA | Uso_Linea | Uso_TrimLinea | Nro_Entidades | Dif_Entidades | Saldo_Consumo | ... | Prestamo_vigente | Promed_6Mdeuda | EDAD | SEXO | EST_CIVIL | ANTIGUEDAD_MES | REGION | Flag_LimProv | SUELDO_ESTIMADO | Deuda_Cubierta%
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
201506 | 1 | 3770 | 12 | 0 | 0.000000 | 0.000000 | 1 | -1 | 271.12 | ... | 457 | 3754.333333 | 25.0 | M | S | 23.0 | LIMA NORTE | 1 | 3531.0 | 0.071915
201506 | 2 | 1300 | 6 | 0 | 0.000000 | 0.000000 | 1 | 0 | 11200.00 | ... | 11200 | 1581.333333 | 33.0 | M | S | 56.0 | LIMA ESTE | 1 | 1322.0 | 8.615380
201506 | 3 | 7800 | 36 | 0 | 0.429507 | 0.225615 | 5 | -2 | 20156.45 | ... | 4778 | 10241.000000 | 26.0 | M | S | 20.0 | LIMA MODERNA | 1 | 4234.0 | 2.584160
201506 | 4 | 6630 | 12 | 0 | 0.000000 | 0.000000 | 1 | 1 | 20485.14 | ... | 0 | 5797.333333 | 51.0 | M | S | 166.0 | NORTE | 0 | 6647.0 | 3.089760
201506 | 5 | 15497 | 36 | 1 | NaN | NaN | 1 | 0 | 1682.83 | ... | 1935 | 16755.333330 | 35.0 | M | C | 55.0 | NORTE | 0 | 2094.0 | 0.108590
... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ...
201508 | 87552 | 32500 | 36 | 0 | 0.225158 | 0.448000 | 1 | 0 | 20450.26 | ... | 35820 | 6914.000000 | 25.0 | M | S | 43.0 | LIMA NORTE | 1 | 3277.0 | 0.629238
201507 | 87553 | 19500 | 18 | 0 | 0.133990 | 0.096868 | 3 | -1 | 22128.11 | ... | 11880 | 5740.333333 | 48.0 | M | C | 203.0 | LIMA NORTE | 1 | 9804.0 | 1.134770
201506 | 87554 | 20800 | 24 | 0 | NaN | NaN | 2 | 0 | 0.00 | ... | 12688 | 1717.166666 | 35.0 | F | C | 149.0 | LIMA MODERNA | 1 | 10900.0 | 0.000000
201508 | 87555 | 22816 | 36 | 0 | 0.015731 | 0.084942 | 1 | 0 | 16716.47 | ... | 33950 | 291.750000 | 40.0 | M | S | 33.0 | SIERRA CENTRAL | 0 | 1500.0 | 0.732664
201508 | 87556 | 13845 | 36 | 0 | NaN | NaN | 2 | -1 | 2018.52 | ... | 3698 | 1.500000 | 38.0 | M | S | 161.0 | LIMA ESTE | 1 | 2104.0 | 0.145794


<p>87556 rows × 22 columns</p>
</div>
    <div class="colab-df-buttons">

  <div class="colab-df-container">
    <button class="colab-df-convert" onclick="convertToInteractive('df-e6d01938-ce35-416d-8fc2-75f31e5e9618')" title="Convert this dataframe to an interactive table." style="display: block;">

  <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960">
    <path d="M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z"></path>
  </svg>
    </button>

  <style>
    .colab-df-container {
      display:flex;
      gap: 12px;
    }

    .colab-df-convert {
      background-color: #E8F0FE;
      border: none;
      border-radius: 50%;
      cursor: pointer;
      display: none;
      fill: #1967D2;
      height: 32px;
      padding: 0 0 0 0;
      width: 32px;
    }

    .colab-df-convert:hover {
      background-color: #E2EBFA;
      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);
      fill: #174EA6;
    }

    .colab-df-buttons div {
      margin-bottom: 4px;
    }

    [theme=dark] .colab-df-convert {
      background-color: #3B4455;
      fill: #D2E3FC;
    }

    [theme=dark] .colab-df-convert:hover {
      background-color: #434B5C;
      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);
      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));
      fill: #FFFFFF;
    }
  </style>

    <script type="">
      const buttonEl =
        document.querySelector('#df-e6d01938-ce35-416d-8fc2-75f31e5e9618 button.colab-df-convert');
      buttonEl.style.display =
        google.colab.kernel.accessAllowed ? 'block' : 'none';

      async function convertToInteractive(key) {
        const element = document.querySelector('#df-e6d01938-ce35-416d-8fc2-75f31e5e9618');
        const dataTable =
          await google.colab.kernel.invokeFunction('convertToInteractive',
                                                    [key], {});
        if (!dataTable) return;

        const docLinkHtml = 'Like what you see? Visit the ' +
          '<a target="_blank" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'
          + ' to learn more about interactive tables.';
        element.innerHTML = '';
        dataTable['output_type'] = 'display_data';
        await google.colab.output.renderOutput(dataTable, element);
        const docLink = document.createElement('div');
        docLink.innerHTML = docLinkHtml;
        element.appendChild(docLink);
      }
    </script>
  </div>


  <div id="id_a678993d-ed22-4e40-8511-1fe310f34bb9">
    <style>
      .colab-df-generate {
        background-color: #E8F0FE;
        border: none;
        border-radius: 50%;
        cursor: pointer;
        display: none;
        fill: #1967D2;
        height: 32px;
        padding: 0 0 0 0;
        width: 32px;
      }

      .colab-df-generate:hover {
        background-color: #E2EBFA;
        box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);
        fill: #174EA6;
      }

      [theme=dark] .colab-df-generate {
        background-color: #3B4455;
        fill: #D2E3FC;
      }

      [theme=dark] .colab-df-generate:hover {
        background-color: #434B5C;
        box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);
        filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));
        fill: #FFFFFF;
      }
    </style>
    <button class="colab-df-generate" onclick="generateWithVariable('df')" title="Generate code using this dataframe." style="display: block;">

  <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px">
    <path d="M7,19H8.4L18.45,9,17,7.55,7,17.6ZM5,21V16.75L18.45,3.32a2,2,0,0,1,2.83,0l1.4,1.43a1.91,1.91,0,0,1,.58,1.4,1.91,1.91,0,0,1-.58,1.4L9.25,21ZM18.45,9,17,7.55Zm-12,3A5.31,5.31,0,0,0,4.9,8.1,5.31,5.31,0,0,0,1,6.5,5.31,5.31,0,0,0,4.9,4.9,5.31,5.31,0,0,0,6.5,1,5.31,5.31,0,0,0,8.1,4.9,5.31,5.31,0,0,0,12,6.5,5.46,5.46,0,0,0,6.5,12Z"></path>
  </svg>
    </button>
    <script type="">
      (() => {
      const buttonEl =
        document.querySelector('#id_a678993d-ed22-4e40-8511-1fe310f34bb9 button.colab-df-generate');
      buttonEl.style.display =
        google.colab.kernel.accessAllowed ? 'block' : 'none';

      buttonEl.onclick = () => {
        google.colab.notebook.generateWithVariable('df');
      }
      })();
    </script>
  </div>

    </div>
  </div>
</div></div></div><span id="output-footer"></span></div></body></html><!--EndFragment-->
</body>
</html>

3) Análisis Exploratorio de Datos Univariado
Variable target : FLAG_VENTA
<html>
<body>
<!--StartFragment--><html><head></head><body><div id="output-area"><span id="output-header"> </span><div id="output-body"><div class="display_data output-id-1"><div class="output_subarea output_html rendered_html">
  <div id="df-e7afd6c2-a5cb-4a3f-91ad-bb2657c7a2ff" class="colab-df-container">
    <div>
<style scoped="">
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>

  | Conteo Absoluto | Porcentaje (%)
-- | -- | --

84064 | 96.01
3492 | 3.99


</div>
    <div class="colab-df-buttons">

  <div class="colab-df-container">
    <button class="colab-df-convert" onclick="convertToInteractive('df-e7afd6c2-a5cb-4a3f-91ad-bb2657c7a2ff')" title="Convert this dataframe to an interactive table." style="display: block;">

  <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960">
    <path d="M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z"></path>
  </svg>
    </button>

  <style>
    .colab-df-container {
      display:flex;
      gap: 12px;
    }

    .colab-df-convert {
      background-color: #E8F0FE;
      border: none;
      border-radius: 50%;
      cursor: pointer;
      display: none;
      fill: #1967D2;
      height: 32px;
      padding: 0 0 0 0;
      width: 32px;
    }

    .colab-df-convert:hover {
      background-color: #E2EBFA;
      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);
      fill: #174EA6;
    }

    .colab-df-buttons div {
      margin-bottom: 4px;
    }

    [theme=dark] .colab-df-convert {
      background-color: #3B4455;
      fill: #D2E3FC;
    }

    [theme=dark] .colab-df-convert:hover {
      background-color: #434B5C;
      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);
      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));
      fill: #FFFFFF;
    }
  </style>

    <script type="">
      const buttonEl =
        document.querySelector('#df-e7afd6c2-a5cb-4a3f-91ad-bb2657c7a2ff button.colab-df-convert');
      buttonEl.style.display =
        google.colab.kernel.accessAllowed ? 'block' : 'none';

      async function convertToInteractive(key) {
        const element = document.querySelector('#df-e7afd6c2-a5cb-4a3f-91ad-bb2657c7a2ff');
        const dataTable =
          await google.colab.kernel.invokeFunction('convertToInteractive',
                                                    [key], {});
        if (!dataTable) return;

        const docLinkHtml = 'Like what you see? Visit the ' +
          '<a target="_blank" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'
          + ' to learn more about interactive tables.';
        element.innerHTML = '';
        dataTable['output_type'] = 'display_data';
        await google.colab.output.renderOutput(dataTable, element);
        const docLink = document.createElement('div');
        docLink.innerHTML = docLinkHtml;
        element.appendChild(docLink);
      }
    </script>
  </div>


  <div id="id_e4314512-049b-4205-ab63-750eddbbe6ff">
    <style>
      .colab-df-generate {
        background-color: #E8F0FE;
        border: none;
        border-radius: 50%;
        cursor: pointer;
        display: none;
        fill: #1967D2;
        height: 32px;
        padding: 0 0 0 0;
        width: 32px;
      }

      .colab-df-generate:hover {
        background-color: #E2EBFA;
        box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);
        fill: #174EA6;
      }

      [theme=dark] .colab-df-generate {
        background-color: #3B4455;
        fill: #D2E3FC;
      }

      [theme=dark] .colab-df-generate:hover {
        background-color: #434B5C;
        box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);
        filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));
        fill: #FFFFFF;
      }
    </style>
    <button class="colab-df-generate" onclick="generateWithVariable('distribution_table')" title="Generate code using this dataframe." style="display: block;">

  <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px">
    <path d="M7,19H8.4L18.45,9,17,7.55,7,17.6ZM5,21V16.75L18.45,3.32a2,2,0,0,1,2.83,0l1.4,1.43a1.91,1.91,0,0,1,.58,1.4,1.91,1.91,0,0,1-.58,1.4L9.25,21ZM18.45,9,17,7.55Zm-12,3A5.31,5.31,0,0,0,4.9,8.1,5.31,5.31,0,0,0,1,6.5,5.31,5.31,0,0,0,4.9,4.9,5.31,5.31,0,0,0,6.5,1,5.31,5.31,0,0,0,8.1,4.9,5.31,5.31,0,0,0,12,6.5,5.46,5.46,0,0,0,6.5,12Z"></path>
  </svg>
    </button>
    <script type="">
      (() => {
      const buttonEl =
        document.querySelector('#id_e4314512-049b-4205-ab63-750eddbbe6ff button.colab-df-generate');
      buttonEl.style.display =
        google.colab.kernel.accessAllowed ? 'block' : 'none';

      buttonEl.onclick = () => {
        google.colab.notebook.generateWithVariable('distribution_table');
      }
      })();
    </script>
  </div>

    </div>
  </div>
</div></div></div><span id="output-footer"></span></div></body></html><!--EndFragment-->
</body>
</html>

 

