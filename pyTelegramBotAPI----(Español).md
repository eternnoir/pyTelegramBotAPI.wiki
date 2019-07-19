**pyTelegramBotAPI  - telebot**

<p align="center">Una implementación de simple y extensible en Python para <a href="https://core.telegram.org/bots/api"> Telegram Bot API.</a>.

[![Download Month](https://img.shields.io/pypi/v/pyTelegramBotAPI.svg)](https://pypi.python.org/pypi/pyTelegramBotAPI)
[![Build Status](https://travis-ci.org/eternnoir/pyTelegramBotAPI.svg?branch=master)](https://travis-ci.org/eternnoir/pyTelegramBotAPI)

  * [Primeros Pasos.](#getting-started)
  * [Escribiendo el Primer Bot](#writing-your-first-bot)
    * [Prerrequisitos](#prerequisites)
    * [Un simple Bot, que devuelve lo que tu enviaste](#a-simple-echo-bot)
  * [Documentación General del API](#general-api-documentation)
    * [Tipos de Datos](#types)
    * [Metodos](#methods)
    * [Uso general de la API](#general-use-of-the-api)
      * [Message handlers](#message-handlers)
      * [Callback Query handlers](#callback-query-handler)
      * [TeleBot](#telebot)
      * [Reply markup](#reply-markup)
      * [Inline Mode](#inline-mode)
  * [Uso avanzado de la API](#advanced-use-of-the-api)
    * [Entrega asíncrona de mensajes.](#asynchronous-delivery-of-messages)
    * [Enviando mensajes de texto grandes](#sending-large-text-messages)
    * [Controlando la cantidad de hilos utilizados por TeleBot](#controlling-the-amount-of-threads-used-by-telebot)
    * [El "listener".](#the-listener-mechanism)
    * [Usando "web hooks"](#using-web-hooks)
    * ["Logging](#logging)
    * [Proxy](#proxy)
  * [Lo nuevo en la biblioteca](#new-in-library)
  * [F.A.Q.](#faq)
    * [Bot 2.0](#bot-20)
    * [¿Cómo puedo distinguir un Usuario o un Grupo de Chat en message.chat?](#how-can-i-distinguish-a-user-and-a-groupchat-in-messagechat)
  * [Grupo de Chat de Telegram](#the-telegram-chat-group)
  * [Más ejemplos](#more-examples)
  * [Bots utilizando esta API](#bots-using-this-api)

Jordan Molina Alfaro - Costa Rica - 2019 @jmirsteinban

## Primeros Pasos.

Esta API esta probada en: Python 2.6 Python 2.7 Python 3.4 Pypy Pypy 3.

Hay dos formas de instalar la biblioteca:
* Installation using pip (a Python package manager)*:

```
$ pip install pyTelegramBotAPI
```
* Installation from source (requires git):

```
$ git clone https://github.com/eternnoir/pyTelegramBotAPI.git
$ cd pyTelegramBotAPI
$ python setup.py install




