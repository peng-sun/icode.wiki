http://lintcode.com/en/problem/merge-k-sorted-lists/

## MinHeap solution
```
/**
 * Definition for ListNode.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int val) {
 *         this.val = val;
 *         this.next = null;
 *     }
 * }
 */ 
public class Solution {
    /**
     * @param lists: a list of ListNode
     * @return: The head of one sorted list.
     */

    protected Comparator<ListNode> nodeComparator = new Comparator<ListNode>(){
        @Override
	    public int compare(ListNode n1, ListNode n2) {
            return (int) (n1.val - n2.val);
        }
	};
     
    public ListNode mergeKLists(List<ListNode> lists) {  
        // write your code here
        
        if (lists == null || lists.size() == 0) return null;
        
        Queue<ListNode> minHeap = new PriorityQueue<>(lists.size(), nodeComparator);
        
        for (int i=0; i<lists.size(); i++) {
            if (lists.get(i) != null) {
                minHeap.offer(lists.get(i));
            }
        }
        
        ListNode start = null;
        
        if (minHeap.size()>0) {
            start = minHeap.poll();
            
            if (start.next != null) {
                minHeap.offer(start.next);
            }
        }
        else {
            return null;
        }
        
        ListNode current = start;
        
        while (minHeap.size()>0) {

            ListNode node = minHeap.poll();
            
            current.next = node;
            
            current = node;
            
            if (node.next != null) {
                minHeap.offer(node.next);
            }

        }
        
        return start;
        
    }
}
```