# EcoSync

## EcoSync: The Circular Exchange
A high-performance, geo-spatial platform connecting local businesses to share unused resources and reduce industrial waste in real-time.

## Problem
Small businesses often discard usable raw materials (flour, wood scraps, textiles) because the cost of storage or traditional logistics outweighs the value. Meanwhile, neighboring businesses are buying those same materials at full price. EcoSync bridges this gap using a hyper-local, real-time sharing economy.

## Solution
### 1. High-Performance Geo-Spatial Querying 
Standard databases struggle with coordinate-based searches. EcoSync utilizes PostGIS and GIST Indexing to perform sub-second spatial queries.

### 2. Real-Time State Synchronization
To prevent "race conditions" where two users claim the same resource, I implemented a WebSocket layer using Socket.io.

## Interface Overview

### Interactive Resource Mapping
<img width="976" height="639" alt="Gemini_Generated_Image_wyr0xtwyr0xtwyr0" src="https://github.com/user-attachments/assets/50c2d974-61a9-420f-837b-c2ca793bac0a" />
