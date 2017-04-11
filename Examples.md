All examples are part of the tests sourcecode at **diffutils/examples** or are simply tests. The examples are reduced to present the interesting parts of it.

## Task 1: Compute the difference between to files and print its deltas ##
File: **ComputeDifference.java**

```
//build simple lists of the lines of the two testfiles
List<String> original = Files.readAllLines(new File(ORIGINAL).toPath());
List<String> revised = Files.readAllLines(new File(RIVISED).toPath());

//compute the patch: this is the diffutils part
Patch<String> patch = DiffUtils.diff(original, revised);

//simple output the computed patch to console
for (Delta<String> delta : patch.getDeltas()) {
    System.out.println(delta);
}
```


## Task 2: Get the file in unified format and apply it as the patch to given text ##
File: **ApplyPatch.java**

```
List<String> original = Files.readAllLines(new File(ORIGINAL).toPath());
List<String> patched = Files.readAllLines(new File(PATCH).toPath());

// At first, parse the unified diff file and get the patch
Patch<String> patch = UnifiedDiffUtils.parseUnifiedDiff(patched);

// Then apply the computed patch to the given text
List<String> result = DiffUtils.patch(original, patch);

//simple output to console
System.out.println(result);
```

## Task 3: Compute the difference between to texts and print it in human-readable side-by-side view ##

**Solution:**

_Coming soon..._
