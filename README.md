# LiveBeats

Play music together with Phoenix LiveView!

Visit [livebeats.fly.dev](http://livebeats.fly.dev) to try it out, or run locally:

  * Create a [Github OAuth app](https://docs.github.com/en/developers/apps/building-oauth-apps/creating-an-oauth-app) from [this page](https://github.com/settings/applications/new)
    - Set the app homepage to `http://localhost:4000` and `Authorization callback URL` to `http://localhost:4000/oauth/callbacks/github`
    - After completing the form, click "Generate a new client secret" to obtain your API secret
  * Export your GitHub Client ID and secret:

        export LIVE_BEATS_GITHUB_CLIENT_ID="..."
        export LIVE_BEATS_GITHUB_CLIENT_SECRET="..."

    - If on Windows, create file env.bat and place

      ```
        set LIVE_BEATS_GITHUB_CLIENT_ID=...
        set LIVE_BEATS_GITHUB_CLIENT_SECRET=...
      ```

      then run `call env.bat`

  * Install dependencies with `mix deps.get`
  * Create database
    ```
      docker run --name live-beats-postgres -e POSTGRES_PASSWORD=postgres -d -p 5432:5432 postgres
    ```
  * Create and migrate your database with `mix ecto.setup`
  * Start Phoenix endpoint with `mix phx.server` or inside IEx with `iex -S mix phx.server`

Now you can visit [`localhost:4000`](http://localhost:4000) from your browser.