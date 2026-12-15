# Unique-Binary-Search-Trees
Unique Binary Search Trees 
class Solution(object):
    def generateTrees(self, n):
        def build(start, end):
            if start > end:
                return [None]
            res = []
            for root_val in range(start, end + 1):
                for left in build(start, root_val - 1):
                    for right in build(root_val + 1, end):
                        root = TreeNode(root_val)
                        root.left = left
                        root.right = right
                        res.append(root)
            return res
        return build(1, n)