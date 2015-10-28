The majority of dev tasks have been automated using `drush` and `cap`. The rake files for various capistrano tasks can be found under `lib/capistrano`.

Its best to use `rvm` to manage any ruby dependencies. Setup the environment so the gemset name is the same as defined by capistrano's `set :application`, which should be the same as the drupal profile's machine name.


# Stages

Use the examples under the `config/` directory to setup `deploy.rb` and the stage specific files. You'll need one `"stage".rb` file for each "stage", placing them under the `config/deploy` directory.


# Deployment

## End-to-end setup and deploy

    cap "stage" deploy:check drupal:make deploy drupal:migrate init=true

# Tasks

## deploy

    cap "stage" deploy

Will checkout, build, test, and publish the installation profile. Add `branch="name"` to deploy a specific branch, tag, or commit. 

## migrate

    cap "stage" drupal:migrate

Migrate data from the last release forward to the current release. Add `init="name or a release number"` on the command line to specify which release to use as the source, or `init=true` to use the initialization config defined in the stage.rb file.

## make

    cap "stage" drupal:make

Make a "site-install" ready Drupal including all needed dependencies defined in `drupal-or-core.make` and `gladstone_org.make`

## download remote releases

    cap "stage" drupal:pull                    

Pull a remote release into the local working directory. The release will be downloaded into a folder named `"stage"` under the directory defined by `set deploy_to` in the "stage".rb file, typically this will show up as directory under `htdocs/` named the same as the `"stage"`` pulled from in the command.

    cap "stage" drupal:pull:symlink   

Symlink a pulled remote's release to the local dev copy equivalents, i.e. if a remote's features directory is downloaded then this command will symlink it to local features directory instead, so local dev changes will reflect in the "pulled" instance. This is useful for building remotely and debugging locally, without having to constantly push/pull code changes or nuke the remote.

    cap "stage" drupal:unlock[release]         

Correct all the drush altered permissions so that we can remove or change files and directories.

    cap "stage" drush:run[command]            

Run an arbitrary drush command on the remote `"stage"`