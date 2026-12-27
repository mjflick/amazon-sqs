# amazon-sqs

Amazon's message queues (SQS) for [Strada](https://github.com/strada-lang/strada-lang): send, receive, delete, batches, FIFO queues, workers.
Also for servers that speak the same protocol, such as ElasticMQ. Nothing to install besides OpenSSL for https.

```bash
pacco add amazon-sqs
```

```strada
use lib "pacco_modules";
use Amazon::SQS;
use IO::Socket::SSL;

func main() int {
    my $sqs = Amazon::SQS->new(
        access_key => core::getenv("AWS_ACCESS_KEY_ID") // "x",
        secret_key => core::getenv("AWS_SECRET_ACCESS_KEY") // "x",
        endpoint => "http://localhost:9324");          # leave this out for Amazon, and give a region

    my $q = $sqs->create_queue("readme-jobs", VisibilityTimeout => 60);
    $q->send("resize 17", attributes => { "size" => 640 });

    foreach my $m ($q->receive(max => 10, wait => 5)) {
        say($m->body() . " " . $m->attribute("size"));
        $m->delete();                                  # or it comes again
    }
    $q->delete();
    return 0;
}
```

`$q->work(func ($m) { ... })` receives without end and deletes what was done. The comments at the top of `lib/Amazon/SQS.strada`,
`SQS/Queue.strada` and `SQS/Message.strada` are the reference (`stradadoc FILE`).

## Limits

- Credentials are given by the program; it does not look for profiles or instance roles.
- Text only, as SQS wants it: encode other bytes, for example with `MIME::Base64`.
- One request after the other.

## Tested against

ElasticMQ 1.6. The signature of every request was checked with Amazon's Python SDK (botocore), and its content against the SDK's description of the service.
It was not tried with Amazon itself. The tests in `t/server.strada` need a server:

```bash
AMAZON_SQS_TEST_ENDPOINT=http://localhost:9324 pacco check
```
