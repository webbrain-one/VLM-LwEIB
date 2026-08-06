

## [**Aprendizaje con Sesgos Inductivos Enriquecidos para Modelos de Visión-Lenguaje (IJCV2025)**](https://link.springer.com/article/10.1007/s11263-025-02354-1)<br>
[Lingxiao Yang](https://zjjconan.github.io/), [Ru-Yuan Zhang](https://ruyuanzhang.github.io/), [Qi Chen](https://scholar.google.com.hk/citations?user=TL4VFM4AAAAJ&hl=zh-CN), [Xiaohua Xie](https://cse.sysu.edu.cn/content/2478)<br>
Universidad Sun Yat-sen, Universidad de Shanghai Jiao Tong<br>

### 🔥🔥 Nuevo trabajo
Otro trabajo relacionado ha sido publicado en T-PAMI2026 que podría interesarle: <br>
> MMA++: Effective Multi-Modal Adaptation for Vision-Language Models. <br>
> Lingxiao Yang, Ru-Yuan Zhang, Yanchen Wang and Xiaohua Xie <br>
> IEEE Transactions on Pattern Analysis and Machine Intelligence, 2026 <br>
> [[Paper](https://ieeexplore.ieee.org/document/11534926/)] [[Code](https://github.com/ZjjConan/VLM-MMApp)]

## Aspectos Destacados

![LwEIB](docs/framework.png)

> **<p align="justify"> Resumen:** Los Modelos de Visión-Lenguaje, preentrenados en pares de imagen y texto a gran escala, sirven como modelos base sólidos para el aprendizaje por transferencia en una variedad de tareas posteriores. Para tareas de generalización *few-shot*, es decir, cuando el modelo se entrena con muestras *few-shot* y luego se prueba en categorías o conjuntos de datos no vistos, debe hallarse un equilibrio entre generalización y discriminación al ajustar estos modelos. Los enfoques existentes suelen basarse en una o dos estrategias durante el entrenamiento para aprender conocimiento específico de la tarea, mientras se preserva tanto como sea posible la representación agnóstica a la tarea. Sin embargo, estos métodos pasan por alto la importancia de otros sesgos inductivos útiles, limitando así sus capacidades de generalización. En este trabajo, proponemos un método: Aprendizaje con Sesgos Inductivos Enriquecidos (LwEIB) para explorar múltiples sesgos inductivos a los niveles de texto, modelo y optimización. Específicamente, primero proponemos enriquecer las descripciones de texto elaboradas manualmente con descripciones generadas por un Modelo de Lenguaje Grande (LLM) para cada categoría. Para capturar mejor las señales estructurales tanto en lingüística como en visión, diseñamos dos nuevos adaptadores para los codificadores de texto e imagen, respectivamente. Además, proponemos un método de optimización lento-rápido para explorar de manera más eficiente distintos grados de adaptación, aprendiendo representaciones específicas de la tarea mientras se mantienen las agnósticas a la tarea. Validamos empíricamente la efectividad de LwEIB en tres conjuntos de referencia ampliamente utilizados. Cabe destacar que nuestro LwEIB supera a numerosos métodos del estado del arte en todas las métricas de evaluación, demostrando su eficacia y versatilidad. </p>

## Contribuciones

- Proponemos un nuevo marco de ajuste fino eficiente en parámetros: Aprendizaje con Sesgos Inductivos Enriquecidos (LwEIB), que se puede entrenar de extremo a extremo para aprovechar múltiples sesgos inductivos. <p></p>
- Proponemos tres niveles de sesgos inductivos, *es decir*, a nivel de texto, a nivel de modelo y a nivel de optimización, para aumentar la generalización de los VLM en configuraciones de *few-shot*. <p></p>
- Evaluamos LwEIB en tres tareas de generalización con pocas muestras ampliamente utilizadas y desafiantes. Los resultados experimentales muestran que LwEIB logra un rendimiento líder entre todos los métodos comparados en todos los conjuntos de referencia evaluados.

## Todos los Resultados en Tres Conjuntos de Referencia
Los resultados que se muestran a continuación son la precisión promedio en 3 configuraciones de prueba evaluadas. Consulte nuestro artículo para más detalles.

| Method | Base2New (HM) | Cross-Datasets | Domain Generalization | Avg |
| -----: | :-----------: | :------------: | :-------------------: | :-: |
| [CLIP](https://arxiv.org/abs/2103.00020)      | 71.70 | 65.15 | 57.18 | 64.67
| [CoOp](https://arxiv.org/abs/2109.01134)      | 71.66 | 63.88 | 59.28 | 64.94
| [CoCoOp](https://arxiv.org/abs/2203.05557)    | 75.83 | 65.74 | 59.91 | 67.16
| [MaPLe](https://arxiv.org/abs/2210.03117)     | 78.55 | 66.30 | 60.27 | 68.37
| [PromptSRC](https://arxiv.org/pdf/2307.06948) | 79.97 | 65.81 | 60.65 | 68.81
| [HPT](https://arxiv.org/pdf/2312.06323)       | 80.23 | 67.74 | 60.71 | 69.56
| **LwEIB (Paper)**                             | 81.21 | 68.61 | 60.84 | 70.22
| **LwEIB (This repo)**                         | 81.18 | 68.79 | 60.83 | **70.27**
------------------------------------------------------------
<p></p>

Algunos hiperparámetros en **configs** difieren ligeramente de los de nuestro artículo, lo que proporciona un mejor rendimiento promedio en los tres conjuntos de referencia (ver arriba). 

<p></p>

Proporcionamos todos los modelos entrenados y registros, basados en este repositorio, para reproducir los resultados (**70.27**) en [BaiduYunPan](https://pan.baidu.com/s/1ZEsQBNOqO7HrrU3tczHeGA) (passcode: **6hge**) y [Google Drive](https://drive.google.com/drive/folders/12UMfd9ECXS3WvauXOtn7W0muzSNTVHwf?usp=drive_link).


## Instalación 
Este código se basa en el excelente proyecto [CoOp](https://github.com/KaiyangZhou/CoOp), por lo que debe seguir sus pasos de configuración:

Primero, debe instalar el entorno `dassl` - [Dassl.pytorch](https://github.com/KaiyangZhou/Dassl.pytorch). Simplemente siga las instrucciones descritas [aquí](https://github.com/KaiyangZhou/Dassl.pytorch#installation) para instalar `dassl` y PyTorch. Después, ejecute `pip install -r requirements.txt` dentro de `VLM-LwEIB/` para instalar algunos paquetes adicionales requeridos por [CLIP](https://github.com/openai/CLIP) (esto debe hacerse cuando `dassl` esté activado).

Segundo, debe seguir [DATASETS.md](docs/DATASETS.md) para instalar los conjuntos de datos.


## Cómo Ejecutar
```bash
# arg1 = id de gpu utilizado
# arg2 = número de semilla
# usando el siguiente comando para el experimento base2new
bash run_base2new.sh 0 1

# usando el siguiente comando para los experimentos cross-datasets y domain-generalization
bash run_xd.sh 0 1
```

------------------------------------------------------------

## Cita
Si encuentra que nuestro trabajo o este repositorio es útil para su investigación, cite amablemente el siguiente artículo:

```bash
@article{LwEIB-Yang2025,
  title={Learning with Enriched Inductive Biases for Vision-Language Models},
  author={Yang, Lingxiao and Zhang, Ru-Yuan and Chen, Qi and Xie, Xiaohua},
  journal={International Journal of Computer Vision},
  year={2025},
  publisher={Springer}
}
```

## Agradecimientos
Nuestro código se basa en los repositorios [Co-CoOp](https://github.com/KaiyangZhou/CoOp), [CoOp](https://github.com/KaiyangZhou/CoOp) y [MMA](https://github.com/ZjjConan/VLM-MultiModalAdapter). Agradecemos a los autores por haber publicado su código.
