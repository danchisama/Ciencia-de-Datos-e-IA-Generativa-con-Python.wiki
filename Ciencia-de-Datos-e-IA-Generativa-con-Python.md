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

<html>
<body>
<!--StartFragment-->
Conteo Absoluto | Porcentaje (%)
-- | --

84064 | 96.01
3492 | 3.99

<!--EndFragment-->
</body>
</html>

<img width="589" height="432" alt="image" src="https://github.com/user-attachments/assets/ed60be56-d5b5-4b9a-82eb-be8d323c463c" />
