# Free Fire Bot - Linux

A Python-based Free Fire game bot deployed on Vercel.

## Deployment to Vercel

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Login to your Vercel account:
   ```bash
   vercel login
   ```

3. Deploy the project:
   ```bash
   vercel
   ```

## Local Development

To run the bot locally:

```bash
npm start
```

Or directly with Python:

```bash
python Nm.py
```

## Testing Pb2 Modules

To test if all protobuf modules are correctly imported:

```bash
npm test
```

Or directly with Python:

```bash
python simple_test.py
```

## Project Structure

- `Nm.py` - Main bot implementation
- `Pb2/` - Protobuf generated Python files
- `api/` - Vercel serverless functions
- `requirements.txt` - Python dependencies
- `vercel.json` - Vercel configuration
- `runtime.txt` - Python runtime version

## Requirements

- Python 3.9+
- Dependencies listed in `requirements.txt`