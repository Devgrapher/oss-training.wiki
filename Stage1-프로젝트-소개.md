## 소개

**프로젝트명:** react

**분야 및 한줄 정의:** Front개발용 자바스크립트 라이브러리

**사용 언어:** Javascript

## 사용법
```
class HelloMessage extends React.Component {
  render() {
    return <div>Hello {this.props.name}</div>;
  }
}

ReactDOM.render(
  <HelloMessage name="John" />,
  document.getElementById('container')
);
```
## 프로젝트 구성

```
-rw-r--r--   1 Brent  staff     922 Sep  2 15:53 .babelrc
-rw-r--r--   1 Brent  staff     293 Sep  2 15:53 .editorconfig
-rw-r--r--   1 Brent  staff     458 Sep  2 15:53 .eslintignore
-rw-r--r--   1 Brent  staff    1945 Sep  2 15:53 .eslintrc.js
-rw-r--r--   1 Brent  staff    1124 Sep  2 15:53 .flowconfig
drwxr-xr-x  13 Brent  staff     442 Sep  2 15:54 .git
-rw-r--r--   1 Brent  staff      12 Sep  2 15:53 .gitattributes
drwxr-xr-x   4 Brent  staff     136 Sep  2 15:53 .github
-rw-r--r--   1 Brent  staff     454 Sep  2 15:53 .gitignore
-rw-r--r--   1 Brent  staff    7519 Sep  2 15:53 .mailmap
-rw-r--r--   1 Brent  staff   25739 Sep  2 15:53 AUTHORS
-rw-r--r--   1 Brent  staff   91593 Sep  2 15:53 CHANGELOG.md
-rw-r--r--   1 Brent  staff     229 Sep  2 15:53 CONTRIBUTING.md
-rw-r--r--   1 Brent  staff    1526 Sep  2 15:53 LICENSE
-rw-r--r--   1 Brent  staff   18523 Sep  2 15:53 LICENSE-docs
-rw-r--r--   1 Brent  staff     585 Sep  2 15:53 LICENSE-examples
-rw-r--r--   1 Brent  staff    1974 Sep  2 15:53 PATENTS
-rw-r--r--   1 Brent  staff    4776 Sep  2 15:53 README.md
-rw-r--r--   1 Brent  staff    1195 Sep  2 15:53 circle.yml
drwxr-xr-x  33 Brent  staff    1122 Sep  2 15:53 docs
drwxr-xr-x   8 Brent  staff     272 Sep  2 15:53 eslint-rules
drwxr-xr-x   9 Brent  staff     306 Sep  2 15:53 fixtures
drwxr-xr-x   4 Brent  staff     136 Sep  2 15:53 flow
drwxr-xr-x   4 Brent  staff     136 Sep  2 15:53 mocks
-rw-r--r--   1 Brent  staff    4307 Sep  2 15:53 package.json
drwxr-xr-x   7 Brent  staff     238 Sep  2 15:53 packages
drwxr-xr-x  18 Brent  staff     612 Sep  2 15:53 scripts
drwxr-xr-x  11 Brent  staff     374 Sep  2 15:53 src
-rw-r--r--   1 Brent  staff  165799 Sep  2 15:53 yarn.lock
```

## 총 라인 수

```
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
JavaScript                     558          12199          13302          98541
Markdown                       216           7420              0          18133
Sass                            73            635            355           3105
YAML                            10              4              7           1173
HTML                            41             73             46           1084
JSON                            28              0              0           1037
CSS                             10            256            114            853
C/C++ Header                     3            176            206            676
C++                              4            110             71            650
TypeScript                       5             69             79            533
CoffeeScript                     1             77              2            349
Ruby                             4             19             15            141
Bourne Shell                    11             34              9            131
XML                              1              0              0             20
make                             1              0              0              3
-------------------------------------------------------------------------------
SUM:                           966          21072          14206         126429
-------------------------------------------------------------------------------
```