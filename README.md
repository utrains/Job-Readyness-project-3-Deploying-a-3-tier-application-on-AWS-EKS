# Deploying a production-ready 3-tier application on AWS EKS 

Deploy a detailed 3-tier application on an EKS cluster. The application consists of a React frontend for the user interface, a Flask backend API for business logic, and a private connection to an RDS PostgreSQL database for persistent storage.


## **Why the heck Kubernetes?**

If you're in the tech space in 2025, you must have heard the term Kubernetes. If you haven't, then something isn't right; check if you've been sleeping for the last decade!

Jokes apart, Kubernetes has become an incredibly popular tool for running large-scale, containerized applications or microservices with ease. If you want to stay relevant in your job as a DevOps engineer, SRE, or developer, you must know how to work with Kubernetes.

Setting up and running Kubernetes can be complex, which is why most popular public cloud providers offer Kubernetes managed services. The most polular ones are EKS (AWS), GKE (GCP), and AKS (Azure).

I will use EKS, AWS's managed Kubernetes service, to deploy my 3-tier application. EKS provides you with a managed Kubernetes control plane and gives you options to run your workload exactly how you want.

**You have 3 options to choose to run your workload in EKS:**

* **Managed Node Group** — AWS manages the nodes, scaling, updates, etc.

* **Self-managed node group** — You manage the nodes, set up the autoscaling, patch the nodes, etc. These are useful when you want to configure the nodes for your needs (security, compliance) and choose when and how to patch your cluster nodes.

* **Fargate Nodes** — Run your workload without EC2 nodes using a fargate profile (AWS manages everything for you). This has limitations as you cannot use persistent volumes with Fargate; it only supports EFS.


# About The app: React, Flask, and PostgreSQL

This project demonstrates a 3-tier application architecture using React for the frontend, Flask for the backend, and PostgreSQL as the database.

## Project Overview

- **Frontend**: Built with [React](https://reactjs.org/), a JavaScript library for building user interfaces.
- **Backend**: Powered by [Flask](https://flask.palletsprojects.com/), a lightweight WSGI web application framework.
- **Database**: Uses [PostgreSQL](https://www.postgresql.org/), a powerful, open-source object-relational database system.

## Prerequisites

Ensure the following tools are installed on your system before proceeding:

- [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/)
- Basic understanding of containerized applications

---

## Getting Started

### 1. Build and Start the Containers

Run the following command to build and start the application containers:

```bash
docker-compose up --build
```

This will build the Docker images and start the containers for the frontend, backend, and database.

---

### 2. Initialize the Database (First-Time Setup Only)

In a new terminal, initialize the database by running the following commands:

```bash
docker-compose exec backend flask db upgrade
```

This applies the database migrations.

Next, seed the database with initial data:

```bash
docker-compose exec backend python seed_data.py
```

---

### 3. Stop the Application

To stop the application and remove the containers, run:

```bash
docker-compose down
```

---

### 4. Restart the Application

To restart the application, first stop it (if running) and then start it again:

```bash
docker-compose down
docker-compose up --build
```

Feel free to explore and modify the project to suit your learning needs. Happy coding!