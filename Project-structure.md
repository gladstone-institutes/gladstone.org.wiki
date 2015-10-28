# Special branches 

*SCM based on [Git-flow](http://nvie.com/posts/a-successful-git-branching-model/)*

Branch membership is determined by a series of branch specific .gitignore files based on the configuration [here](http://cogniton-mind.tumblr.com/post/1423976659/howto-gitignore-for-different-branches). 

<dl>
    <dt>content</dt>
    <dd>all source data needed to "initialize" a <code>drush site-install</code>. At build time, <code>drush make</code> will download this branch from a private server</dd>
</dl>

# Directories

<dl>
    <dt>config/</dt>
    <dd>stage specific settings for capistrano, drush, and supporting services, along with templates. </dd>
    <dt>exports</dt>
    <dd>serialized config dumps from the database</dd>
    <dt>htdocs</dt>
    <dd>automatically created during local builds, or when a remote build is downloaded locally; is also ignored by git</dd>
    <dt>lib</dt>
    <dd>plugins and extension to dev tooling</dd>
    <dt>libraries</dt>
    <dd>contrib module dependencies</dd>
    <dt>modules/content</dt>
    <dd><strong>content</strong> branch specific modules and data</dd>
    <dt>modules/custom</dt>
    <dd>custom modules not yet broken-out into their own projects, so are bundled with the profile here</dd>
    <dt>modules/dev</dt>
    <dd>developer tooling</dd>
    <dt>modules/features</dt>
    <dd>site specific configuration</dd>
    <dt>modules/migrations</dt>
    <dd>import/export migrations from older sites, also intra-release migrations between major versions</dd>
    <dt>modules/updates</dt>
    <dd>experimental meta-code for programmatically altering features<dd>
    <dt>patches</dt>
    <dd>build specific patches to core and/or contrib</dd>
    <dt>theme</dt>
    <dd>bundled themes</dd>    
</dl>
