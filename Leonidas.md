## The Template Trees and The Annotations
TBD

## The Matcher
The `PsiTreeMatcher` class has the `match` method. It gets two `PsiElement`s that represent the partial tree that we want to match from the user and the generic template we are trying to match to, which is called the `fromTree`. The matcher basically traverses the trees simultaneously and checks that the structure is the same, i.e they are the same type, they have the same type of children and more. Using the `putUserData` and the `getUserData` methods we can check other constrains (for example number of statements in block).

If `match` returns `true` for those trees it means we can apply the tip the `fromTree` represents on this partial tree in the user's source.

## The Replacer
After checking if the user's tree matches the template using `PsiTreeMatcher` if the answer was `true`we can apply the tip, which means we should replace the partial tree from the user's source with a new partial tree as defined in the tip, this is done with the `Replacer` class.

The main method in this class is `replace` which gets the user's partial tree that matched the `fromTree` of the current tip, a builder that includes the `fromTree` and a generic template tree that represents the structure of the specific part of code we apply the tip on after the we apply it, this tree is called `toTree`. This method also gets a `PsiRewrite` as a parameter.
We traverse the `fromTree` and the user's tree and create mapping from the id's of elements in the template tree to the corresponding element in the user's tree. Afterwards we traverse the `toTree` and change it so that instead of having generic elements it will have the user's corresponding elements (this is determined by the mapping we created before). After we finished creating a new partial tree that represents the user's part of source after we applied the tip, we replace the user's tree with the new tree we created.

**important note:** the corresponding elements in the `fromTree` and the `toTree` have the same ids, this what makes the algorithm work.