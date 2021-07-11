# Environment Variables
The following environment variables are used by Rema:

- `PORT` : Defines what port Rema runs on.  
  Default: `8080`.
- `DB` : The MongoDB connection URI.  
  Default: `http://localhost/rema`.
- `NODE_ENV` : The runtime environment used by the server (Express).  
  Values: `production`, and `development`.  
  Startup       | Default Value
  ---           | ---
  `npm run dev` | `development`
  `npm start`   | `production`
- `HIDE_DEBUG_OUTPUT` : Any non-empty value prevents all
  the console debug output.

# Made with ❤ by [Param](https://www.paramsid.com).