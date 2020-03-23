Welcome to the G-Cloud wiki!

https://console.cloud.google.com
you need a project

https://subscription.packtpub.com/book/virtualization_and_cloud/9781788837675/2/ch02lvl1sec15/the-google-cloud-shell

CH-2

odpre
https://console.cloud.google.com/cloudshell/open?git_repo=https://github.com/PacktPublishing/Google-Cloud-Platform-for-Developers&page=editor&print=misc/hello.txt&open_in_editor=README.md

preview
https://8080-dot-2966570-dot-devshell.appspot.com/?authuser=0

https://de.wikipedia.org/wiki/Groovy
https://en.wikipedia.org/wiki/Apache_Groovy 

CH-3

https://developers.google.com/apis-explorer

gcloud compute instances list --zones us-central1-a
gcloud compute instances list --log-http
gcloud version
gcloud info
gcloud auth list
gcloud services list --available --format=json['no-undefined']
gcloud docker

CH-4

https://console.cloud.google.com/appengine/start?project=possible-bolt-175018&walkthrough_tutorial_id=python_gae_quickstart&cloudshell=true

git clone https://github.com/GoogleCloudPlatform/python-docs-samples
cd python-docs-samples/appengine/standard_python37/hello_world
https://en.wikipedia.org/wiki/Flask_(web_framework)
virtualenv --python python3 \
    ~/envs/hello_world
source \
    ~/envs/hello_world/bin/activate
pip install -r requirements.txt
python main.py

https://8080-dot-2966570-dot-devshell.appspot.com/?authuser=0

gcloud app create > 7 = West EU
gcloud app deploy app.yaml \
    --project possible-bolt-175018
gcloud app browse

https://possible-bolt-175018.appspot.com
gcloud app logs tail -s default

https://cloud.google.com/python/django/appengine?hl=de
https://cloud.google.com/appengine/docs/standard/python3/building-app/?hl=de

gcloud components install app-engine-go

Simulated service integrations such as Memcache and Datastore will be shared across services, as they are in App Engine..

Container Registry > Images
docker pull eu.gcr.io/possible-bolt-175018/app-engine-tmp/app/ttl-2h:dfa47be8-42cb-4a95-9d38-9e8dcadd4eb2
docker pull eu.gcr.io/possible-bolt-175018/app-engine-tmp/app/ttl-2h@sha256:55b5ac0bdba62bfab618ad7e1ee84f7bd65698b6ef1f93aca686e12556698819

https://console.cloud.google.com/gcr/images/google-appengine/GLOBAL

CH-6

https://us-central1-possible-bolt-175018.cloudfunctions.net/function-1

/**
 * Responds to any HTTP request.
 *
 * @param {!express:Request} req HTTP request context.
 * @param {!express:Response} res HTTP response context.
 */
exports.helloWorld = (req, res) => {
  let message = req.query.message || req.body.message || 'Hello World!';
  res.status(200).send(message);
};

exports.hello = (req, res) => {
  name = req.query.name || 'unknown';
  console.log('got request for ' + name);
  res.send('Hello, ' + name + '!');
};

curl <PROVIDED_URL>?name=user
gcloud beta functions deploy example01 --trigger-http --entry-point=helloGET

=====

https://developers.googleblog.com/

https://subscription.packtpub.com/book/virtualization_and_cloud/9781788834308
https://www.packtpub.com/virtualization-and-cloud/google-cloud-platform-cookbook
