# Minimal Landing Page Builder (n8n Prototype)

This folder contains simple HTML templates you can use with n8n to automatically generate landing pages.

## Folder Structure

templates/
    restaurant.html
    startup.html
    apartment.html

output/
    (generated pages will appear here)

## How It Works

Each template contains placeholders:

{{business_name}}
{{description}}
{{location}}
{{phone}}

n8n will replace these values with information from a form submission.

## Basic n8n Workflow

Webhook → Choose Template → Read File → Replace Variables → Save HTML

## Example Input (form data)

business_name = Joe's Pizza  
description = Best pizza in Chicago  
location = Chicago  
phone = 123-456-7890

## Result

n8n generates:

output/joespizza.html

Open it in a browser and you have a landing page.

## Next Step (after prototype)

Form → n8n → Generate HTML → Deploy to Vercel/GitHub → Send live link to customer
