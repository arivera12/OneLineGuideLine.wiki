OneLine and the OneLine Tool both gives you an abstraction of the basic workflow of any service like web api and cruds that consumes an api.

The backend is a dynamic and fully restful api using jwt as the authorization mechanism with support of JSON, csv and xml (xml is turned off by default) and all api methods are available only to the Admin Role/Group.

The frontend uses blazor which is a microsoft supported single page application arquitecture with support to native platform using the same web code.

Your starting point will be:
- Implement business, data, and security rules to the backend and frontend.
- Implement custom dashboards with reports and/or visual to users by their roles and/or permissions.
- Implement device specific api if needed.
- Implement third party integrations if needed
  - There are a few integrations already out of the box ready to use for you like: 
    - SMTP 
      - SMTP credentials
      - Sendgrid
    - SMS 
      - SMTP credentials
      - Twilio
    - Cloud Storage
      - Microsoft Azure
      - Amazon Web Services
      - Google Cloud Platform
      - Local Disk (Blobs, Messaging)
      - Zip Archive (Blobs)
      - In-Memory (Blobs, Messaging)
      - FTP (Blobs)
- Customize data format if needed.
- Customize or implement user friendly data view layout and formatting if needed.
- Customize or fix translation that may have not be translated correctly or other translation is prefered.