> This guidance is for a story which is currently in progress and may not be applicable yet.

This repository comes with seed data so you can pre-populate the database with example users and registrations. This should never be done in production, but can be useful for testing.

Run `bundle exec rake db:seed` to add the seeds to your existing databases, or `bundle exec rake db:reset` to wipe the databases and then add the seeds.

You can add your own custom seeds by adding a JSON file to the `db/seeds` folder. You will need to re-run a seeding command afterwards to add it.

## reg_identifiers

If no `reg_identifier` is provided, the app will generate one on seeding. This are incremental and based on the tier, so CBDU1 will be followed by CBDU2 or CBDL2, and so on.

The counter for `reg_identifier` numbers is stored in the registrations database.

You can also provide a specific `reg_identifier` with your seeds – for example, if you need to use a specific URL for an acceptance test. `reg_identifier`s have to be unique.

Seeds with defined `reg_identifier`s are loaded first to avoid clashing with the automatically-generated `reg_identifier`s other seeds may have.

## Heroku

To reset the database in Heroku because of restrictions at the firewall in the environments we work in, using the CLI to run commands generally times out.

So instead log into your Heroku dashboard and select the **waste-carriers-renewals** app. In the top right corner click the **More** button and then select **Run console**. You'll then be presented with a window into which you can add the `rake db:reset` command and run it.