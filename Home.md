# Документация к библиотеке `ExplainitAll`


## Описание

**ExplainitAll** — это библиотека для интерпретируемого ИИ, предназначенная для интерпретации генеративных моделей (GPT-like), и векторизаторов, например, Sbert. Библиотека предоставляет пользователям инструменты для анализа и понимания работы этих сложных моделей.

## Установка

Для установки **ExplainitAll** выполните следующую команду, чтобы установить модуль inseq:

* Оптимизирована скорость установки

```bash
pip install git+https://github.com/Bots-Avatar/inseq2
```

* Оригинальный модуль

```bash
pip install inseq
```

* Далее установите саму библиотеку:

```bash
pip install git+https://github.com/Bots-Avatar/ExplainitAll
```

## Описание файлов с исходным кодом

* QA (QA RAG сеттинг, методы описания интерпретаций с помощью LLM)

  * extractive_qa_sbert (Ретривел система ответов на вопрос)
    * QABotsBase.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/QABotsBase.py)]
    * SVDBert.py   [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/SVDBert.py)]
   * interp_qa (RAG QA, адаптировано под задачу интерпретации)
     * KNNWithGenerative.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/KNNWithGenerative.py)]

* gpt_like_interp (Интерпретатор GPT-подобных моделей)

  * dl.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/dl.py)]
  * inseq_helpers.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/inseq_helpers.py)]
  * interp.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/interp.py)]
  * viz.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/viz.py)]

* GUI (Пользовательский интерфейс на Gradio)

  * interface.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/interface.py)]

* clusters.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/clusters.py)]
* nlp.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/nlp.py)]
* stat_helpers.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/stat_helpers.py)]