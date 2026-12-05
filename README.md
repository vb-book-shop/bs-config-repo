# 📦 bs-config-repo

**Centralized Configuration Repository for BookStore Microservices**  
*The single source of truth for all shared and service-specific configurations, consumed by Spring Cloud Config Server.*

---

## 🎯 Purpose

In a distributed microservices architecture, managing configuration across multiple environments (dev, staging, prod) and services can quickly become chaotic. 

This repository serves as the **Git backend** for the Spring Cloud Config Server. It stores all `YAML` and `properties` files for the BookStore ecosystem, allowing configurations to be version-controlled, audited, and updated dynamically without redeploying the services.
