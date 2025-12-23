## Workflow Overview
This n8n workflow retrieves daily weather forecast from the WeatherAPI, stores the result in Supabase, and sends a formatted weather forecast message to your desired recipient email address.

## Installation & Setup 

- Import Workflow
    1. In n8n, create a new workflow.
    2. Click the three dots on the header and select *Import from File*.
    3. Import `weather-workflow.json`
    4. The workflow will be imported with all nodes and connections.

- API Setup & Key Configuration

    To run this workflow, you need to configure the following APIs and credentials in n8n:

    **WeatherAPI**  
    1. Sign up at https://www.weatherapi.com/
    2. Get API key from WeatherAPI dashboard
    3. In n8n, go to **Daily Weather Forecast** (HTTP Request) node, 
        - Select *Generic Credentials Type* in "Authentication"
        - Select *Query Auth* in "Generic Auth Type" 
        - Select *Create new credential* in "Query Auth"
    4. In the n8n query auth account window, enter *key* in "Name" and your *&lt;api-key&gt;* in "Value"
    
    **Gmail OAuth2**
    1. In n8n, go to either Gmail node 
    2. Go to "Credential to connect with" and select *Create new credential*
    2. Follow n8n's OAuth setup [docs](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/?utm_source=n8n_app&utm_medium=credential_settings&utm_campaign=create_new_credentials_modal)
    3. Authorize your Gmail account

- Supabase Setup
    1. Create a Supabase project
    2. Create a table with the following sql:

    ```
    create table public.weather_logs (
    id uuid not null default gen_random_uuid (),
    run_at timestamp without time zone not null,
    city text null,
    avg_temperature real null,
    min_temperature real null,
    max_temperature real null,
    temperature_unit text null,
    condition text null,
    humidity smallint null,
    wind_speed real null,
    wind_speed_unit text null,
    uv real null,
    alert_type text null,
    raw_response json null,
    precipitation real null,
    snow_chance smallint null,
    constraint weather_logs_pkey primary key (id)
    ) TABLESPACE pg_default;
    ```
    3. Go to "Project Settings" > "Data API" and note down your Project URL 
    4. Go to "API Keys" > "Legacy anon, service_role API keys" and note down your service_role secret
    5. In n8n, click on the **Store in Database** node and create new credential
        - Host: &lt;project-url&gt;
        - Service Role Secret: &lt;service-role-secret&gt;
        - Allowed HTTP Request Domains: All 

- Update Recipent Email
    - In the **Error Message** and **Send Email** Gmail nodes, change the send to field to your desired recipient email address.


## Running the Workflow
1. The workflow is triggered to run daily at 12AM by default after publishing.
2. To run it manually, click on "Execute workflow"
3. Check your email for the daily weather summary


## Workflow Screenshot
![Workflow Screenshot](image.png)
