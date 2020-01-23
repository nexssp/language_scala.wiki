To avoid errors like:

**Script .scala does not take arguments:** "--" "--test" "--nocache" etc. etc. ammonite

You need to add to the ammonite script:
```scala
@main
def main(s: String*): Unit = {
//   println(s)
}
```
