You can use the following Terraform configuration:

## Cloudfront
<details>
<summary>cloudfront.tf</summary>

```hcl
locals {
  static_dist_origin_id = "S3-static"
  redirect_dist_origin_id = "S3-static"
}

resource "aws_cloudfront_origin_access_identity" "main" {
  comment = var.domain
}

resource "aws_cloudfront_distribution" "main" {
  depends_on = [aws_acm_certificate_validation.main]
  aliases = [var.domain]
  enabled = true
  is_ipv6_enabled = true
  price_class = "PriceClass_200"
  origin {
    domain_name = aws_s3_bucket.static.website_endpoint
    origin_id = local.static_dist_origin_id
    custom_origin_config {
      http_port = 80
      https_port = 443
      origin_protocol_policy = "http-only"
      origin_ssl_protocols = ["TLSv1.1", "TLSv1.2"]
    }
  }
  default_cache_behavior {
    allowed_methods = ["GET", "HEAD", "OPTIONS"]
    cached_methods = ["GET", "HEAD"]
    compress = true
    target_origin_id = local.static_dist_origin_id

    forwarded_values {
      query_string = true
      query_string_cache_keys = ["page"]

      cookies {
        forward = "all"
      }
    }

    viewer_protocol_policy = "redirect-to-https"

    function_association {
      event_type   = "viewer-request"
      function_arn = aws_cloudfront_function.main.arn
    }

    min_ttl                = 0
    default_ttl            = 3600
    max_ttl                = 3600
  }
  viewer_certificate {
    acm_certificate_arn = aws_acm_certificate.main.arn
    minimum_protocol_version = "TLSv1.1_2016"
    ssl_support_method = "sni-only"
  }
  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }
}

resource "aws_cloudfront_function" "main" {
  name    = "main"
  runtime = "cloudfront-js-2.0"
  publish = true
  code    = file("cloudfront.js")
}

resource "aws_cloudfront_distribution" "www_redirect" {
  aliases = ["www.${var.domain}"]
  default_cache_behavior {
    allowed_methods = ["GET", "HEAD", "OPTIONS"]
    cached_methods = ["GET", "HEAD"]
    compress = true
    forwarded_values {
      query_string = false
      cookies {
        forward = "all"
      }
    }
    target_origin_id = local.redirect_dist_origin_id
    viewer_protocol_policy = "redirect-to-https"
  }
  default_root_object = ""
  depends_on = [aws_acm_certificate_validation.main]
  enabled = true
  is_ipv6_enabled = true
  origin {
    domain_name = aws_s3_bucket_website_configuration.www_redirect.website_endpoint
    origin_id = local.redirect_dist_origin_id
    custom_origin_config {
      http_port = 80
      https_port = 443
      origin_protocol_policy = "http-only"
      origin_ssl_protocols = ["TLSv1.1", "TLSv1.2"]
    }
  }
  price_class = "PriceClass_200"
  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }
  viewer_certificate {
    acm_certificate_arn = aws_acm_certificate.main.arn
    minimum_protocol_version = "TLSv1.1_2016"
    ssl_support_method = "sni-only"
  }
}
```
</details>

<details>
<summary>cloudfront.js</summary>

```js
async function handler(event) {
    if (event.request.uri.endsWith("/")) {
        event.request.uri += "index.html";
    }
    if (event.request.querystring.page) {
        event.request.uri += `%3Fpage%3D${event.request.querystring.page.value}`;
    }
    event.request.querystring = {};
    return event.request;
}
```
</details>

## S3
<details>
<summary>s3.tf</summary>

```hcl
locals {
    default_cache_control = "no-transform, public, max-age=3600"
    mime_types = jsondecode(file("./mime.json"))
}

resource "aws_s3_bucket" "static" {
  acl    = "private"
  bucket = "${var.name}-website-static"
  cors_rule {
    allowed_headers = ["*"]
    allowed_methods = ["GET"]
    allowed_origins = ["https://${var.domain}", "https://www.${var.domain}"]
  }

  website {
    error_document = "index.html"
    index_document = "index.html"
  }
}

data "aws_iam_policy_document" "static" {
  statement {
    sid       = "cloudfront"
    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.static.arn}/*"]

    principals {
      type = "*"
      identifiers = ["*"]
    }
  }
}

resource "aws_s3_bucket_policy" "static" {
  depends_on = [aws_cloudfront_origin_access_identity.main]
  bucket     = aws_s3_bucket.static.id
  policy     = data.aws_iam_policy_document.static.json
}

resource "aws_s3_bucket_public_access_block" "static" {
  bucket                  = aws_s3_bucket.static.id
  block_public_acls       = false
  block_public_policy     = false
  ignore_public_acls      = false
  restrict_public_buckets = false
}

resource "aws_s3_bucket_object" "files" {
  bucket = aws_s3_bucket.static.bucket
  cache_control = local.default_cache_control
  content_type = lookup(local.mime_types, reverse(regexall("\\.[0-9a-z]+", lower(each.value)))[0], null)
  etag = filemd5("../build/${each.value}")
  for_each = fileset("../build", "**/*.*")
  key = each.value
  source = "../build/${each.value}"
}

resource "aws_s3_bucket" "www_redirect" {
  bucket = "${var.name}-website-www-redirect"
}

resource "aws_s3_bucket_cors_configuration" "www_redirect" {
  bucket = aws_s3_bucket.www_redirect.id
  cors_rule {
    allowed_headers = ["*"]
    allowed_methods = ["GET"]
    allowed_origins = ["*"]
  }
}

// https://stackoverflow.com/questions/73547197/setting-up-route53-alias-website-domain-deprecation-warning
// https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_website_configuration
resource "aws_s3_bucket_website_configuration" "www_redirect" {
  bucket = aws_s3_bucket.www_redirect.id
  redirect_all_requests_to {
    host_name = var.domain
    protocol = "https"
  }
}

resource "aws_s3_bucket_public_access_block" "www_redirect" {
  bucket = aws_s3_bucket.www_redirect.id
  block_public_acls = true
  block_public_policy = true
  ignore_public_acls = true
  restrict_public_buckets = true
}
```
</details>

## Route53
<details>
<summary>route53.tf</summary>

```hcl
resource "aws_route53_zone" "main" {
  name = var.domain
}

resource "aws_route53_record" "cloudfront" {
  zone_id = aws_route53_zone.main.zone_id
  name = aws_route53_zone.main.name
  type = "A"
  alias {
    name = aws_cloudfront_distribution.main.domain_name
    zone_id = aws_cloudfront_distribution.main.hosted_zone_id
    evaluate_target_health = false
  }
}

resource "aws_route53_record" "cloudfront_www" {
  alias {
    evaluate_target_health = false
    name = aws_cloudfront_distribution.www_redirect.domain_name
    zone_id = aws_cloudfront_distribution.www_redirect.hosted_zone_id
  }
  name = "www.${aws_route53_zone.main.name}"
  type = "A"
  zone_id = aws_route53_zone.main.zone_id
}

resource "aws_route53_record" "cert" {
  name = tolist(aws_acm_certificate.main.domain_validation_options).0.resource_record_name
  type = tolist(aws_acm_certificate.main.domain_validation_options).0.resource_record_type
  records = [tolist(aws_acm_certificate.main.domain_validation_options).0.resource_record_value]
  ttl = 900
  zone_id = aws_route53_zone.main.id
}

```
</details>

## ACM
<details>
<summary>acm.tf</summary>

```hcl
resource "aws_acm_certificate" "main" {
  domain_name = var.domain
  lifecycle {
    create_before_destroy = true
  }
  subject_alternative_names = [
    "*.${var.domain}"
  ]
  validation_method = "DNS"
}

resource "aws_acm_certificate_validation" "main" {
  certificate_arn = aws_acm_certificate.main.arn
  validation_record_fqdns = [aws_route53_record.cert.fqdn]
}
```
</details>

## Variables
<details>
<summary>variable.tf</summary>

```hcl
variable "name" {
  default = "example# "
  type    = string
}

variable "domain" {
  default = "example.com"
  type    = string
}

variable "region" {
  default = "us-east-1"
  type    = string
}

output "s3_bucket" {
  value = aws_s3_bucket.static.bucket
}

output "cloudfront_domain" {
  value = aws_cloudfront_distribution.main.domain_name
}

output "route53_nameservers" {
  value = aws_route53_zone.main.name_servers
}
```
</details>

## Provider
<details>
<summary>provider.tf</summary>

```hcl
provider "aws" {
    profile = "example"
    region = var.region
}

data "aws_caller_identity" "current" {}
```
</details>
