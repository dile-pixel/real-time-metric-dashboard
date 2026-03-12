# GitHub Metrics Dashboard (Pulumi & Grafana)

## Overview
This project is a simple **GitHub Metrics Dashboard** example. It uses **Pulumi** to provision infrastructure, a small **Node.js** webhook receiver to accept GitHub events, and **Grafana** to visualize basic repository activity.

## Features
- **Automated GitHub Metrics Collection** – Uses webhooks to track repository activity.
- **Pulumi Infrastructure as Code (IaC)** – Deploys and configures cloud resources.
- **Grafana Visualization** – Presents GitHub analytics with rich dashboards.
- **Scalable and Flexible** – Supports multiple repositories and event types.

## Tech Stack
- **Pulumi** (Infrastructure as Code)
- **GitHub Webhooks** (Event Processing)
- **Node.js & TypeScript** (Webhook Receiver)
- **Grafana** (Metrics Visualization)
- **Cloudflare Tunnel** (Webhook Exposure)

## Quick Start

- **Install Pulumi and Node.js** on your machine.
- **Install dependencies** for the webhook receiver:

```sh
cd webhook-receiver
npm install
```

- **Run the webhook receiver**:

```sh
npm start
```

The receiver listens on port `4000` by default and exposes the `/github-webhook` endpoint for GitHub webhooks.

- **Expose the receiver** using your preferred tunneling solution (for example, Cloudflare Tunnel or ngrok) and configure a GitHub repository webhook to POST JSON payloads to:


- **Provision infrastructure with Pulumi** (if you want the full dashboard stack) by running `pulumi up` from your Pulumi project directory, then configure Grafana to use your metrics data source.

## License
MIT License. See `LICENSE` for details.
