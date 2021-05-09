一: 二叉树深度
   
    public int treeDepth(TreeNode treeNode) {
        if (treeNode == null) return 0;

        int left = treeDepth(treeNode.left());
        int right = treeDepth(treeNode.right());

        return Math.max(left, right);
    }


二: 二叉树前、中、后序

三: 链表环形

四: 链表反转

五: 排序

六: 二分查找

七: 利用栈实现队列