# Java programming exercises

Fork of [Asterdev-03/Java](https://github.com/Asterdev-03/Java)

Practice one concept at a time with standalone Java programs. Start with terminal exercises before moving on to threads, Swing windows or database access.

## Run a first example

Install a JDK and check that `javac` and `java` are on your path.

```sh
git clone https://github.com/afreenpoly/Java.git
cd Java
cd baisics/misc
javac Prime.java
java Prime
```

Try `7` and `8`. This exercise contains a bug. It prints `Not Prime` for 7 and `Prime` for 8. Inspect the `% 2` check inside the loop and the labels in the final branch. The directory spelling `baisics` matches this checkout. Compile one example at a time, since several classes use the default package.

## Choose a topic

- `baisics/` includes strings, recursion, file operations, threads and multiple classes.
- `data_structures/` contains list, stack and queue examples. Try `javac MyQueue.java` followed by `java MyQueue` in that directory.
- `graphics/` needs a desktop session. Start with `CalcGUI.java`.
- `databse_connectivity/JyothiDB.java` requires MySQL and its JDBC driver. Review the connection settings and use an isolated database because the example changes rows.

## Upstream notes

### FAQ

#### How to contribute in this repo ?
Fork this repo and create pull requests. Genuine ones would be accepted.

#### Will all PR's  be accepted?
Depends  on the quality of PR

#### CONTACT

Aswin K - Linkedin  - https://www.linkedin.com/in/asterdev/
