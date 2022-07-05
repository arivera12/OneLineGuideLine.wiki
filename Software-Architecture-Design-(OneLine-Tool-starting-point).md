OneLine and the OneLine Tool both gives you an abstraction of the basic workflow of any service like web api and cruds that consumes an api.

The backend is a dynamic and fully restful api using jwt as the authorization mechanism with support of JSON, csv and xml (xml is turned off by default) and all api methods are available only to the Admin Role/Group.

The frontend uses blazor which is a microsoft supported single page application arquitecture with support to native platform using the same web code.

Your starting point will be:
- Implement business and security rules to the backend and frontend.
- Implement device specific api if needed.
- Implement data format if needed.
- Implement user friendly data view layout and formatting if needed.
- Fix translation that may have not be translated correctly or other translation is prefered.
- Implement custom dashboards to users by their roles and/or permissions.
- Reports and visuals.