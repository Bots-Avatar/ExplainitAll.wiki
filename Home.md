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
    * QABotsBase.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22QABotsBase.py%22)]
    * SVDBert.py   [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22SVDBert.py%22)]
   * interp_qa (RAG QA, адаптировано под задачу интерпретации)
     * KNNWithGenerative.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22KNNWithGenerative.py%22)]

* gpt_like_interp (Интерпретатор GPT-подобных моделей)

  * dl.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22dl.py%22)]
  * inseq_helpers.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22inseq_helpers.py%22)]
  * interp.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22interp.py%22)]
  * viz.py  [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22viz.py%22)]

* GUI (Пользовательский интерфейс на Gradio)

  * interface.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22interface.py%22)]

* clusters.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22clusters.py%22)]
* nlp.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22nlp.py%22)]
* stat_helpers.py [[Документация](https://github.com/Bots-Avatar/ExplainitAll/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA-%D1%84%D0%B0%D0%B9%D0%BB%D1%83-%22stat_helpers.py%22)]