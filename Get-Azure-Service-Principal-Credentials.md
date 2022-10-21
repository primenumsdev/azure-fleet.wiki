## Get Azure Service Principal Credentials

In order to obtain Azure service principal credentials which are required to run workflow, follow these steps:


1. Login to your Azure Portal account: https://portal.azure.com/


2. Type "Subscription" in the search box and navigate to "Subscriptions" page:

   <img src="https://user-images.githubusercontent.com/82666953/197235415-4dff8759-7b69-43e8-bc63-58e8939a7e50.png" width="500">


3. Click into your subscription to see it's details:

   <img src="https://user-images.githubusercontent.com/82666953/197235699-93392dc6-d8ac-4a05-9d52-d4fd82b35064.png" width="500">


4. You should see a similar page:

   <img src="https://user-images.githubusercontent.com/82666953/197235848-12e725bc-1579-4de6-8a61-3cd09327a19d.png" width="500">


5. Open Cloud Shell:
   
   <img src="https://user-images.githubusercontent.com/82666953/197183981-b5bd999c-5bbc-48c3-ac27-cfef5c2bdfaf.png" width="500">


6. You should see similar page:

   <img src="https://user-images.githubusercontent.com/82666953/197184069-15c995a8-5f7b-4c79-9e90-f49076cef0b1.png" width="500">


7. Click on "Bash" link.


8. Click on "Create storage" button:

   <img src="https://user-images.githubusercontent.com/82666953/197184105-5ee2049e-d7ba-4a5d-be67-53bb8aa1134a.png" width="500">


9. Wait until you see following page:

   <img src="https://user-images.githubusercontent.com/82666953/197184343-c8107e06-c0a8-419b-8018-7866cefb32dd.png" width="500">


10. Copy your subscription ID:

   <img src="https://user-images.githubusercontent.com/82666953/197184380-485fbcd8-ede4-42f4-a27d-6b04cabbb385.png" width="500">


11. Replace `{subscription-id}` with your subscription ID that you have copied, copy and run following command into the cloud shell:

   ```bash
   az ad sp create-for-rbac --name "azure-fleet" --role contributor \
                            --scopes /subscriptions/{subscription-id} \
                            --sdk-auth
   ```


12. You should see a similar result:

   <img src="https://user-images.githubusercontent.com/82666953/197236880-37353d79-ac98-4e4e-8677-7ae239418747.png" width="500">


13. Copy the JSON output and save it as `AZURE_CREDENTIALS` actions secret.


14. In your repository go to Settings > Secrets > Actions page:
 
   <img src="https://user-images.githubusercontent.com/82666953/197237208-1a054d0d-182d-40c7-ba0d-ea1768b9cef0.png" width="500">


15. Click "New repository secret" button:

   <img src="https://user-images.githubusercontent.com/82666953/197237392-80fa9f22-6a9e-440f-b014-3490a2f760fb.png" width="500">


16. Add new repository secret:

   <img src="https://user-images.githubusercontent.com/82666953/197237777-4d4a2bf2-fe46-412a-8213-bf9650fde080.png" width="500">


17. Click "Add secret" button.
