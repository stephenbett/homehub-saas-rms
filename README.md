# 🏢 HomeHub SaaS RMS — Enterprise Multi-Tenant Rental & Property Management Platform

[![NET Version](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![Angular Version](https://img.shields.io/badge/Angular-20.0-DD0031?style=for-the-badge&logo=angular)](https://angular.dev/)
[![Architecture](https://img.shields.io/badge/Architecture-Clean%20%7C%20DDD%20%7C%20CQRS-blue?style=for-the-badge)](https://microservices.io/)
[![Database](https://img.shields.io/badge/Database-MS%20SQL%20Server-CC292B?style=for-the-badge&logo=microsoft-sql-server)](https://www.microsoft.com/sql-server)
[![FinTech](https://img.shields.io/badge/FinTech-Safaricom%20M--Pesa-green?style=for-the-badge)](https://developer.safaricom.co.ke/)
[![Status](https://img.shields.io/badge/Status-Production--Ready%20Core-brightgreen?style=for-the-badge)](#-project-roadmap--status)

> **Architectural Portfolio Showcase**  
> *This repository serves as a technical architecture blueprint and engineering showcase for **HomeHub SaaS RMS**, a commercial-grade, multi-tenant Property & Rental Management Platform. The proprietary source code resides in a private enterprise repository.*

---

## 📌 Executive Summary

**HomeHub SaaS RMS** is a cloud-native, enterprise-grade multi-tenant Rental Management System designed around a **"No-Code SaaS"** product vision. It empowers property management companies, landlords, and estate managers to self-configure and automate entire property portfolios without software engineer intervention.

The platform handles complex real-world real estate operations, including **strict tenant isolation**, **automated double-entry financial ledger accounting**, **FIFO payment allocation**, **FinTech mobile money integrations**, and **dynamic subdomain branding**.

---

## 📐 System Architecture Overview

HomeHub is built using **Domain-Driven Design (DDD)**, **Clean Architecture**, and **CQRS (Command Query Responsibility Segregation)** with **MediatR** to ensure strict separation of concerns, high testability, and enterprise scalability.

flowchart TD
    Client["Angular 20 Dynamic SPA"] -->|"Dynamic Subdomain & X-Tenant-Id"| API["ASP.NET Core Web API Gateway"]
    
    subgraph Security["Security & Tenant Scope Layer"]
        API --> Auth["JWT & Custom Claims Auth"]
        Auth --> Middleware["TenantResolutionMiddleware"]
        Middleware --> Scope["Scoped ITenantContext"]
    end

    subgraph Backend["Backend Core - Clean Architecture"]
        Scope --> CQRS["MediatR CQRS Pipeline"]
        CQRS --> Handlers["Command / Query Handlers"]
        Handlers --> Domain["Domain Aggregates & Business Rules"]
        Handlers --> Services["Infrastructure & External Services"]
    end

    subgraph Data["Data & Storage Layer"]
        Handlers --> EF["EF Core DbContext"]
        EF --> Filter["Global Query Filters: CompanyId == TenantContext"]
        Filter --> DB[("MS SQL Server Database")]
    end

    subgraph External["External Integrations"]
        Services --> MPesa["Safaricom M-Pesa FinTech Gateway"]
        Services --> Comms["SMTP / ExpressSMS / Meta WhatsApp API"]
        Services --> DataEng["Excel Parsing Engine - Utility Billing"]
    end

