## Deployment

1. The following PRs must be merged
   * Core (Issue, no PR yet): https://github.com/ProcessMaker/processmaker/issues/2887
   * `php` https://github.com/ProcessMaker/docker-executor-php/issues/5
   * `lua` https://github.com/ProcessMaker/docker-executor-lua/issues/3
   * `node` https://github.com/ProcessMaker/docker-executor-node/pull/3
   * `python` - No PR, updated on develop
   * `java` https://github.com/ProcessMaker/docker-executor-java/pull/2
   * `csharp`

1. Put php, lua, and node on Packagist. Republish the others.

### Testing
* Verify that base images were automatically built and deployed to docker hub as processmaker4/executor-{lang}

### Setup
1. Install any executors you would like on the instance with `composer require processmaker/docker-executor-{lang}`
1. The install script for each language must be re-run from core, even if the language was previously installed. For example: `php artisan docker-executor-php:install`


## Usage
In an instance of PM4, click on Admin on the top menu, then Script Executors on the side menu.