# Pinata Server

A serverless API service built on Cloudflare Workers and Hono framework for generating Pinata IPFS presigned upload URLs.

## Features

- Generate Pinata presigned upload URLs (valid for 30 minutes)
- Global edge deployment with low latency
- Cross-Origin Resource Sharing (CORS) enabled
- Type-safe environment variable management

## Tech Stack

- **Runtime**: [Cloudflare Workers](https://workers.cloudflare.com/)
- **Web Framework**: [Hono](https://hono.dev/)
- **IPFS Service**: [Pinata](https://www.pinata.cloud/)
- **Development Tool**: [Wrangler](https://developers.cloudflare.com/workers/wrangler/)

## API Endpoints

### `GET /`
Health check endpoint

**Response Example:**
```
Hello Hono!
```

### `GET /presigned_url`
Create a Pinata presigned upload URL

**Response Example:**
```json
{
  "url": "https://uploads.pinata.cloud/v3/files/..."
}
```

**URL Validity**: 30 minutes

## Environment Configuration

Configure the following environment variables in the Cloudflare Workers dashboard:

| Variable | Description | Example |
|----------|-------------|---------|
| `PINATA_JWT` | Pinata JWT authentication token | `eyJhbGciOiJIUzI1...` |
| `GATEWAY_URL` | Pinata gateway URL | `example-gateway.mypinata.cloud` |

## Development Guide

### Install Dependencies

```bash
npm install
```

### Local Development

```bash
npm run dev
```

For local development, create a `.dev.vars` file in the project root with your environment variables:

```
PINATA_JWT=your_jwt_token_here
GATEWAY_URL=your_gateway_url_here
```

### Type Generation

Generate type definitions based on Worker configuration:

```bash
npm run cf-typegen
```

### Deploy to Production

```bash
npm run deploy
```

Make sure to configure the environment variables in the Cloudflare Workers dashboard before deploying.

## Project Structure

```
pinata-server/
├── src/
│   └── index.ts          # Main application file with all routes
├── wrangler.jsonc        # Cloudflare Workers configuration
├── package.json          # Project dependencies
└── README.md             # Project documentation
```

## License

MIT
