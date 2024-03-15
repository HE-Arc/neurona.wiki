## Introduction

Some environment variables must be set before using the app. You can store them in an `.env` file with the following format : 

```env
SOME_KEY=some_value
```

## Backend 

### File location

The file must be on the same directory as the `settings.py` file : 

file : `neurona/api/neurona/.env`

### Required variables

#### Passkey relaying party ID

**key** : `PASSKEY_RP_ID`

**default value** : `localhost` 

The value must represent the relying party ID. 

#### Passkey origin

**key** : `PASSKEY_ORIGIN`

**default value** : `localhost:3000`

The origin must match the passkey authentication requests origin

## Frontend

