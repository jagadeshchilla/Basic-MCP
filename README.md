# MCP Server

A Model Context Protocol (MCP) server implementation with multiple tools, integrated with LangChain and LangGraph for building intelligent agents.

## Overview

This project demonstrates how to create and use MCP servers with LangChain/LangGraph agents. It includes two MCP servers (Math and Weather) that expose tools, and a client application that orchestrates these servers to answer user queries using AI agents.

## Features

- **Math Server**: Provides mathematical operations (addition, multiplication) via stdio transport
- **Weather Server**: Provides weather information via HTTP transport
- **Multi-Server Client**: Orchestrates multiple MCP servers using LangChain's MultiServerMCPClient
- **LangGraph Integration**: Uses LangGraph's prebuilt ReAct agent for intelligent tool selection
- **Groq Integration**: Powered by Groq's Qwen model for fast inference

