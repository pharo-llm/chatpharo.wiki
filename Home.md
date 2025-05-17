# ChatPharo Wiki

Welcome to the ChatPharo Wiki! This wiki explains the classes, structure, and interactions in the AI-ChatPharo system, designed for integrating Pharo with LLMs via the Ollama API.

## Table of Contents

1. [Overview](#overview)
. [Core Classes](#core-classes)

   * [Agent](#agent)
   * [OllamaApi](#ollamaapi)
   * [ChatPharo](#chatpharo
   )
3. [Presenters](#presenters)

   * [ChatPharoChatPresenter](#chatpharochatpresenter)
   * [ChatPharoMessagePresenter](#chatpharomessagepresenter)
   * [ChatPharoPresenter](#chatpharopresenter)
   * [ChatPharoSettingsPresenter](#chatpharosettingspresenter)
   * [ChatPharoTemporaryChatPresenter](#chatpharotemporarychatpresenter)
4. [Models](#models)

   * [ChatPharoChat](#chatpharochat)
   * [ChatPharoMessage](#chatpharomessage)
   * [ChatPharoSettings](#chatpharosettings)
   * [ChatPharoTemporaryChat](#chatpharotemporarychat)

---

## Overview

ChatPharo is a modular chat interface that connects Pharo to LLMs using the Ollama API. It separates concerns into adapters, presenters, and model objects for clarity and flexibility.

---

## Core Classes

### Agent

* Manages interaction flow.
* Uses an adapter (like `OllamaApi`) to send prompts and receive responses.
* Stores `systemPrompt`, `promptPrefix`, and `response`.

### OllamaApi

* Communicates with the Ollama backend.
* Provides methods for:

  * Listing models
  * Sending prompts and receiving responses
  * Fetching version and model metadata
* Builds complete prompts with prefix and system messages.

### ChatPharo

* Main entry point.
* Holds settings and multiple chat instances.
* Provides a central presenter.

---

## Presenters

### ChatPharoChatPresenter

* Manages the layout for a single chat session.
* Connects UI elements (text field, buttons) to the chat model.

### ChatPharoMessagePresenter

* Presents a single message pair (user + assistant response).
* Parses content/answer using Microdown.

### ChatPharoPresenter

* Manages the main interface with multiple chat tabs.
* Toolbar includes actions for creating, deleting, and saving chats.

### ChatPharoSettingsPresenter

* Provides a UI for API/model configuration.
* Allows users to refresh model list and select models.

### ChatPharoTemporaryChatPresenter

* Used for transient chat interactions.
* Simple layout with a text field and submit/cancel buttons.

---

## Models

### ChatPharoChat

* Holds chat messages.
* Interacts with Ollama API to get assistant responses.
* Manages prompt processing with background processes.

### ChatPharoMessage

* Stores individual message content and answer.
* Provides its own presenter for UI display.

### ChatPharoSettings

* Stores the current API adapter (`OllamaApi`).
* Allows selecting the active LLM model.

### ChatPharoTemporaryChat

* Lightweight model for one-off interactions.
* Stores `text` and callbacks for submit/cancel.

---

## Notes

* All presenter classes inherit from `SpPresenter`.
* UI layouts are built with `SpBoxLayout` and components like `SpDropListPresenter`, `SpButtonPresenter`, etc.
* JSON serialization uses `STONJSON`, and networking uses `ZnClient`.

