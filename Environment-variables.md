## Introduction

Some environment variables must be set before using the app. You can store them in an `.env` file with the following format : 

```env
SOME_KEY=some_value
```

The environment variables files must **never** be tracked by git ! 

## Backend 

### File location

The file must be on the same directory as the `settings.py` file, like `neurona/api/neurona/.env`

### Required variables

#### Passkey relaying party ID

**key** : `PASSKEY_RP_ID`

**default value** : `localhost` 

The value must represent the relying party ID. 

#### Passkey origin

**key** : `PASSKEY_ORIGIN`

**default value** : `localhost:3000`

The origin must match the passkey authentication requests origin

### Example file 

```env
PASSKEY_RP_ID=localhost
PASSKEY_ORIGIN=localhost:3000
```

## Frontend

### File location 

The file must be located in the same directory as the `package.json` file, like `neurona/frontend/.env`

### Required variables

#### API host

**key** : `VITE_API_URL`

**default value** : `http://localhost:8000/api`

The value represents the API URL. 

### File example 

```env
VITE_API_URL=http://localhost:8000/api
```

