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


3) Análisis Exploratorio de Datos Univariado
Variable target : FLAG_VENTA

<img width="438" height="153" alt="image" src="https://github.com/user-attachments/assets/65ca8788-2f63-4927-b6df-b0e7ee217d75" />

<img width="589" height="432" alt="image" src="https://github.com/user-attachments/assets/ed60be56-d5b5-4b9a-82eb-be8d323c463c" />

**Hallazgo**

Dataset desbalanceada, solo el 3.99% acepta la renovacion de prestamo.
Se deben de aplicar tecnicas de balanceo para no tener problemas a la hora de entrenar el modelo.
Se debera utilizar ROC-AUC o Gini
Cuando la clase de interés es minoritaria, la accuracy puede ser engañosa porque un modelo puede lograr una alta precisión prediciendo la clase mayoritaria. Métricas como ROC-AUC o Gini son superiores porque evalúan la capacidad del modelo para diferenciar entre las clases en todos los posibles puntos de corte, proporcionando una visión más real y robusta del rendimiento predictivo, especialmente para la clase minoritaria que suele ser la de mayor interés de negocio.

#Tipo de datos
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   MES               87556 non-null  int64  
 1   CLIENTE           87556 non-null  int64  
 2   Linea_Renovado    87556 non-null  int64  
 3   Plazo_Renovado    87556 non-null  int64  
 4   FLAG_VENTA        87556 non-null  int64  
 5   Uso_Linea         68364 non-null  float64
 6   Uso_TrimLinea     68364 non-null  float64
 7   Nro_Entidades     87556 non-null  int64  
 8   Dif_Entidades     87556 non-null  int64  
 9   Saldo_Consumo     82370 non-null  float64
 10  Meses_oferta      73700 non-null  float64
 11  Ahorro            87556 non-null  int64  
 12  Prestamo_vigente  87556 non-null  int64  
 13  Promed_6Mdeuda    87556 non-null  float64
 14  EDAD              87555 non-null  float64
 15  SEXO              87555 non-null  object 
 16  EST_CIVIL         87555 non-null  object 
 17  ANTIGUEDAD_MES    87555 non-null  float64
 18  REGION            87538 non-null  object 
 19  Flag_LimProv      87556 non-null  int64  
 20  SUELDO_ESTIMADO   87519 non-null  float64
 21  Deuda_Cubierta%   87556 non-null  float64
dtypes: float64(9), int64(10), object(3)

**Hallazgo:**

* De las 22 variables, 3 son de texto o categoricas (object) y 19 son numericas
* De las 22 variables, 10 cuenta con valores nulos

#Resumen estadístico
<html>
<body>
<!--StartFragment--><html><head></head><body><div id="output-area"><span id="output-header"> </span><div id="output-body"><div class="display_data output-id-1"><div class="output_subarea output_html rendered_html">
  <div id="df-042c14bd-f0af-4cb0-add7-bea888770f06" class="colab-df-container">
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

  | count | mean | std | min | 25% | 50% | 75% | max
-- | -- | -- | -- | -- | -- | -- | -- | --
87556.0 | 201504.906311 | 2.532233 | 201501.0 | 201503.000000 | 201505.000000 | 201507.000000 | 2.015090e+05
87556.0 | 43778.500000 | 25275.384422 | 1.0 | 21889.750000 | 43778.500000 | 65667.250000 | 8.755600e+04
87556.0 | 20938.425511 | 19528.059348 | 700.0 | 9100.000000 | 14300.000000 | 25350.000000 | 1.000000e+05
87556.0 | 32.364327 | 10.976920 | 6.0 | 24.000000 | 36.000000 | 36.000000 | 6.000000e+01
87556.0 | 0.039883 | 0.195686 | 0.0 | 0.000000 | 0.000000 | 0.000000 | 1.000000e+00
68364.0 | 0.128593 | 0.192200 | 0.0 | 0.000000 | 0.030634 | 0.191262 | 1.466976e+00
68364.0 | 0.096935 | 0.204709 | 0.0 | 0.000000 | 0.000000 | 0.069125 | 1.666666e+00
87556.0 | 1.906049 | 1.185088 | 0.0 | 1.000000 | 2.000000 | 3.000000 | 9.000000e+00
87556.0 | -0.112328 | 0.977435 | -5.0 | -1.000000 | 0.000000 | 0.000000 | 5.000000e+00
82370.0 | 14385.172299 | 21570.062428 | 0.0 | 4102.655000 | 8368.145000 | 15786.390000 | 7.227811e+05
73700.0 | 14.704464 | 5.929295 | 1.0 | 11.000000 | 15.000000 | 21.000000 | 2.100000e+01
87556.0 | 10805.548004 | 70683.620687 | -979.0 | 147.000000 | 1208.000000 | 5246.000000 | 8.597760e+06
87556.0 | 19673.293138 | 35031.947983 | -98.0 | 3954.000000 | 10162.000000 | 21453.000000 | 2.132740e+06
87556.0 | 28746.081053 | 122550.094644 | -1123.8 | 1002.791666 | 6363.166666 | 23710.333335 | 9.077797e+06
87555.0 | 43.820753 | 10.822434 | 21.0 | 35.000000 | 43.000000 | 52.000000 | 7.200000e+01
87555.0 | 124.336508 | 74.882609 | 3.0 | 59.000000 | 106.000000 | 189.000000 | 5.610000e+02
87556.0 | 0.525058 | 0.499375 | 0.0 | 0.000000 | 1.000000 | 1.000000 | 1.000000e+00
87519.0 | 4766.287255 | 6003.919849 | 0.0 | 2183.490000 | 3178.120000 | 5599.000000 | 2.409090e+05
87556.0 | 0.737811 | 1.038843 | 0.0 | 0.326458 | 0.548123 | 0.775066 | 5.243420e+01


</div>
    <div class="colab-df-buttons">

  <div class="colab-df-container">
    <button class="colab-df-convert" onclick="convertToInteractive('df-042c14bd-f0af-4cb0-add7-bea888770f06')" title="Convert this dataframe to an interactive table." style="display: block;">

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
        document.querySelector('#df-042c14bd-f0af-4cb0-add7-bea888770f06 button.colab-df-convert');
      buttonEl.style.display =
        google.colab.kernel.accessAllowed ? 'block' : 'none';

      async function convertToInteractive(key) {
        const element = document.querySelector('#df-042c14bd-f0af-4cb0-add7-bea888770f06');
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