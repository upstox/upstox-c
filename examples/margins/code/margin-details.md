## Get margin details for equity delivery orders

Required margin for a delivery BUY of 5 shares of an equity instrument.

```c
#include <stdio.h>
#include <string.h>
#include "upstox_client/upstox.h"
#include "upstox_client/api/ChargeAPI.h"

int main(void) {
    apiClient_setupGlobalEnv();
    apiClient_t *client = upstox_client_create("{your_access_token}");

    int quantity = 5;
    list_t *instruments = list_createList();
    list_addElement(instruments, instrument_create(strdup("NSE_EQ|INE528G01035"), &quantity, strdup("D"), strdup("BUY"), NULL));
    margin_request_t *body = margin_request_create(instruments);

    post_margin_response_t *resp = ChargeAPI_postMargin(client, body);
    if (resp == NULL) {
        printf("Exception when calling ChargeAPI_postMargin: HTTP %ld %s\n", client->response_code, client->errorBody ? client->errorBody : "");
    } else {
        if (resp->data == NULL) {
            printf("no data returned\n");
        } else {
            cJSON *json = post_margin_response_convertToJSON(resp);
            char *out = cJSON_Print(json);
            printf("%s\n", out);
            cJSON_free(out);
            cJSON_Delete(json);
        }
        post_margin_response_free(resp);
    }

    margin_request_free(body);

    apiClient_free(client);
    apiClient_unsetupGlobalEnv();
    return 0;
}
```

## Get margin details for future delivery orders

Required margin for a delivery BUY of one lot (65 units) of a Nifty futures contract.

```c
#include <stdio.h>
#include <string.h>
#include "upstox_client/upstox.h"
#include "upstox_client/api/ChargeAPI.h"

int main(void) {
    apiClient_setupGlobalEnv();
    apiClient_t *client = upstox_client_create("{your_access_token}");

    int quantity = 65;
    list_t *instruments = list_createList();
    list_addElement(instruments, instrument_create(strdup("NSE_FO|67118"), &quantity, strdup("D"), strdup("BUY"), NULL));
    margin_request_t *body = margin_request_create(instruments);

    post_margin_response_t *resp = ChargeAPI_postMargin(client, body);
    if (resp == NULL) {
        printf("Exception when calling ChargeAPI_postMargin: HTTP %ld %s\n", client->response_code, client->errorBody ? client->errorBody : "");
    } else {
        if (resp->data == NULL) {
            printf("no data returned\n");
        } else {
            cJSON *json = post_margin_response_convertToJSON(resp);
            char *out = cJSON_Print(json);
            printf("%s\n", out);
            cJSON_free(out);
            cJSON_Delete(json);
        }
        post_margin_response_free(resp);
    }

    margin_request_free(body);

    apiClient_free(client);
    apiClient_unsetupGlobalEnv();
    return 0;
}
```

## Get margin details for option delivery orders

Required margin for a delivery BUY of one lot (65 units) of a Nifty option contract.

```c
#include <stdio.h>
#include <string.h>
#include "upstox_client/upstox.h"
#include "upstox_client/api/ChargeAPI.h"

int main(void) {
    apiClient_setupGlobalEnv();
    apiClient_t *client = upstox_client_create("{your_access_token}");

    int quantity = 65;
    list_t *instruments = list_createList();
    list_addElement(instruments, instrument_create(strdup("NSE_FO|53628"), &quantity, strdup("D"), strdup("BUY"), NULL));
    margin_request_t *body = margin_request_create(instruments);

    post_margin_response_t *resp = ChargeAPI_postMargin(client, body);
    if (resp == NULL) {
        printf("Exception when calling ChargeAPI_postMargin: HTTP %ld %s\n", client->response_code, client->errorBody ? client->errorBody : "");
    } else {
        if (resp->data == NULL) {
            printf("no data returned\n");
        } else {
            cJSON *json = post_margin_response_convertToJSON(resp);
            char *out = cJSON_Print(json);
            printf("%s\n", out);
            cJSON_free(out);
            cJSON_Delete(json);
        }
        post_margin_response_free(resp);
    }

    margin_request_free(body);

    apiClient_free(client);
    apiClient_unsetupGlobalEnv();
    return 0;
}
```

## Get margin details for MCX delivery orders

Required margin for a delivery BUY of 5 lots of a crude oil futures contract on MCX.

```c
#include <stdio.h>
#include <string.h>
#include "upstox_client/upstox.h"
#include "upstox_client/api/ChargeAPI.h"

int main(void) {
    apiClient_setupGlobalEnv();
    apiClient_t *client = upstox_client_create("{your_access_token}");

    int quantity = 5;
    list_t *instruments = list_createList();
    list_addElement(instruments, instrument_create(strdup("MCX_FO|585909"), &quantity, strdup("D"), strdup("BUY"), NULL));
    margin_request_t *body = margin_request_create(instruments);

    post_margin_response_t *resp = ChargeAPI_postMargin(client, body);
    if (resp == NULL) {
        printf("Exception when calling ChargeAPI_postMargin: HTTP %ld %s\n", client->response_code, client->errorBody ? client->errorBody : "");
    } else {
        if (resp->data == NULL) {
            printf("no data returned\n");
        } else {
            cJSON *json = post_margin_response_convertToJSON(resp);
            char *out = cJSON_Print(json);
            printf("%s\n", out);
            cJSON_free(out);
            cJSON_Delete(json);
        }
        post_margin_response_free(resp);
    }

    margin_request_free(body);

    apiClient_free(client);
    apiClient_unsetupGlobalEnv();
    return 0;
}
```

## Get margin details for currency delivery orders

Required margin for a delivery BUY of 5 lots of a USD-INR futures contract.

```c
#include <stdio.h>
#include <string.h>
#include "upstox_client/upstox.h"
#include "upstox_client/api/ChargeAPI.h"

int main(void) {
    apiClient_setupGlobalEnv();
    apiClient_t *client = upstox_client_create("{your_access_token}");

    int quantity = 5;
    list_t *instruments = list_createList();
    list_addElement(instruments, instrument_create(strdup("NCD_FO|5282"), &quantity, strdup("D"), strdup("BUY"), NULL));
    margin_request_t *body = margin_request_create(instruments);

    post_margin_response_t *resp = ChargeAPI_postMargin(client, body);
    if (resp == NULL) {
        printf("Exception when calling ChargeAPI_postMargin: HTTP %ld %s\n", client->response_code, client->errorBody ? client->errorBody : "");
    } else {
        if (resp->data == NULL) {
            printf("no data returned\n");
        } else {
            cJSON *json = post_margin_response_convertToJSON(resp);
            char *out = cJSON_Print(json);
            printf("%s\n", out);
            cJSON_free(out);
            cJSON_Delete(json);
        }
        post_margin_response_free(resp);
    }

    margin_request_free(body);

    apiClient_free(client);
    apiClient_unsetupGlobalEnv();
    return 0;
}
```
