# Tekrar Notları

## Hangi soruda ne kullanılır?

| Soruda geçen | Aklıma gelmesi gereken | Örnek |
|---|---|---|
| Daha önce gördüm mü, kaç kere geçti | Hash map / set | [217. Contains Duplicate](217_ContainsDuplicate.ipynb), [242. Valid Anagram](242_ValidAnagram.ipynb) |
| Sıralı dizi, palindrom, yerinde değiştir | Two pointers | [125. Valid Palindrome](125_ValidPalindrome.ipynb), [88. Merge Sorted Array](88_MergeSortedArray.ipynb) |
| k uzunluğunda, ardışık parça | Sliding window | [643. Maximum Average Subarray I](643_MaximumAverageSubarrayI.ipynb), [219. Contains Duplicate II](219_ContainsDuplicateII.ipynb) |
| Son eklenenle işlem, eşleşme, geri alma | Stack | [20. Valid Parentheses](20_ValidParentheses.ipynb), [1047. Remove All Adjacent Duplicates In String](1047_RemoveAllAdjacentDuplicatesInString.ipynb) |
| Sağındaki ilk büyük / küçük | Monotonic stack | [496. Next Greater Element I](496_NextGreaterElementI.ipynb), [739. Daily Temperatures](739_DailyTemperatures.ipynb) |
| Sıralı dizide ara, ilk sağlayanı bul | Binary search | [704. Binary Search](704_BinarySearch.ipynb), [278. First Bad Version](278_FirstBadVersion.ipynb) |
| Orta node, döngü | Slow / fast | [876. Middle of the Linked List](876_MiddleOfTheLinkedList.ipynb), [141. Linked List Cycle](141_LinkedListCycle.ipynb) |
| Ağaçta derinlik, yol | DFS | [104. Maximum Depth of Binary Tree](104_MaximumDepthOfBinaryTree.ipynb), [112. Path Sum](112_PathSum.ipynb) |
| Seviye seviye gezme | BFS | [637. Average of Levels in Binary Tree](637_AverageOfLevelsInBinaryTree.ipynb) |
| Izgarada bağlı parçaları bulma | BFS / DFS | [200. Number of Islands](200_NumberOfIslands.ipynb) |
| Kaç farklı yol, en az maliyet | DP | [70. Climbing Stairs](70_ClimbingStairs.ipynb), [746. Min Cost Climbing Stairs](746_MinCostClimbingStairs.ipynb) |
| Biri hariç hepsi çift | XOR | [136. Single Number](136_SingleNumber.ipynb), [268. Missing Number](268_MissingNumber.ipynb) |
| Aralık toplamı, sol / sağ toplam | Prefix sum | [1480. Running Sum of 1d Array](1480_RunningSumOf1dArray.ipynb), [724. Find Pivot Index](724_FindPivotIndex.ipynb), [238. Product of Array Except Self](238_ProductOfArrayExceptSelf.ipynb) |

## Hash Map / Set

- İç içe döngüyle "bu değer var mı" diye bakıyorsam set ya da map ile O(n)'e iner.
- Sadece var / yok lazımsa set, sayı ya da indeks lazımsa map.
- Birebir eşleşme sorularında iki yönlü map gerekiyor: [205. Isomorphic Strings](205_IsomorphicStrings.ipynb), [290. Word Pattern](290_WordPattern.ipynb)
- Gruplama varsa aynı gruba düşenleri ortak bir key'e çevir: [49. Group Anagrams](49_GroupAnagrams.ipynb)

## Two Pointers

- İki uçtan ortaya: [344. Reverse String](344_ReverseString.ipynb), [125. Valid Palindrome](125_ValidPalindrome.ipynb), [977. Squares of a Sorted Array](977_SquaresOfASortedArray.ipynb)
- Aynı yönde, biri okuyor biri yazıyor: [27. Remove Element](27_RemoveElement.ipynb), [283. Move Zeroes](283_MoveZeroes.ipynb)
- İki dizi varsa ve boş yer sondaysa sondan başla: [88. Merge Sorted Array](88_MergeSortedArray.ipynb)
- Hangi ucu ilerletirsem kaybım olmaz diye sor: [11. Container With Most Water](11_ContainerWithMostWater.ipynb)

## Sliding Window

- "Ardışık" ve "k uzunluğunda" kelimeleri geçiyorsa ilk buna bak.
- Yeni geleni ekle, çıkanı düş. Pencereyi baştan hesaplama.
- Boyu sabit değilse sağı ilerlet, şart bozulunca solu çek: [3. Longest Substring Without Repeating Characters](3_LongestSubstringWithoutRepeatingCharacters.ipynb)
- Sorular: [643. Maximum Average Subarray I](643_MaximumAverageSubarrayI.ipynb), [2379. Minimum Recolors to Get K Consecutive Black Blocks](2379_MinimumRecolorsToGetKConsecutiveBlackBlocks.ipynb), [219. Contains Duplicate II](219_ContainsDuplicateII.ipynb)

## Stack / Queue

- En son gelen ilk işlenecekse stack, ilk gelen ilk işlenecekse queue.
- `pop()` ya da `stack[-1]` öncesi stack boş mu bak.
- Queue için `deque`, çünkü `list.pop(0)` O(n).
- Sorular: [682. Baseball Game](682_BaseballGame.ipynb), [844. Backspace String Compare](844_BackspaceStringCompare.ipynb), [933. Number of Recent Calls](933_NumberOfRecentCalls.ipynb), [232. Implement Queue using Stacks](232_ImplementQueueUsingStacks.ipynb)

## Linked List

- `next`'i değiştirmeden önce sakla: [206. Reverse Linked List](206_ReverseLinkedList.ipynb)
- Baştaki node silinebiliyorsa dummy kullan: [203. Remove Linked List Elements](203_RemoveLinkedListElements.ipynb)
- Sondan n. node için iki pointer arasında n fark bırak: [19. Remove Nth Node From End of List](19_RemoveNthNodeFromEndOfList.ipynb)
- Slow / fast döngüsünün koşulu `while fast and fast.next`.
- Boş liste ve tek node'u dene.

## Binary Search

- Dizi sıralıysa ya da cevap bir yerden sonra hep doğru oluyorsa kullanılır.
- Tam değeri arıyorsam `left <= right`, `mid + 1` / `mid - 1`: [704. Binary Search](704_BinarySearch.ipynb)
- İlk sağlayanı arıyorsam `left < right`, `right = mid`: [278. First Bad Version](278_FirstBadVersion.ipynb)
- Dizi olmasa da olur, cevabın aralığında da aranır: [69. Sqrt(x)](69_Sqrt%28x%29.ipynb), [441. Arranging Coins](441_ArrangingCoins.ipynb)
- Döndürülmüş dizide önce hangi yarı sıralı ona bak: [33. Search in Rotated Sorted Array](33_SearchInRotatedSortedArray.ipynb)

## Ağaçlar: DFS ve BFS

| | DFS | BFS |
|---|---|---|
| Nasıl | Recursion ya da stack | Queue |
| Gezme | Bir dalın sonuna kadar | Seviye seviye |
| Yer | O(yükseklik) | O(en geniş seviye) |
| Ne zaman | Derinlik, yol, karşılaştırma | Seviye bilgisi, en kısa mesafe |

- Önce `if not root` durumunu yaz.
- Fonksiyonun ne döndürdüğü ile cevabın aynı olmadığı sorulara dikkat: [543. Diameter of Binary Tree](543_DiameterOfBinaryTree.ipynb), [110. Balanced Binary Tree](110_BalancedBinaryTree.ipynb)
- BST'de inorder sıralı çıkar: [94. Binary Tree Inorder Traversal](94_BinaryTreeInorderTraversal.ipynb)
- BST kontrolünde sadece çocuklara bakma, aralığı aşağı taşı: [98. Validate Binary Search Tree](98_ValidateBinarySearchTree.ipynb)

## Dynamic Programming

1. dp[i] neyi tutuyor, bir cümleyle yaz.
2. dp[i] öncekilerden nasıl çıkıyor?
3. Başlangıç değerleri ne?
4. Sadece son birkaç değer lazımsa dizi tutma.

Sırayla: [509. Fibonacci Number](509_FibonacciNumber.ipynb), [70. Climbing Stairs](70_ClimbingStairs.ipynb), [746. Min Cost Climbing Stairs](746_MinCostClimbingStairs.ipynb), [338. Counting Bits](338_CountingBits.ipynb)

Al / alma seçimi varsa ikisinin büyüğü: [198. House Robber](198_HouseRobber.ipynb)

## Bit

- `a ^ a = 0`, `a ^ 0 = a`
- `n & (n - 1)` en sağdaki 1'i siler: [191. Number of 1 Bits](191_NumberOf1Bits.ipynb), [231. Power of Two](231_PowerOfTwo.ipynb)
- `n & 1` son bit, `n >> 1` son biti atar: [338. Counting Bits](338_CountingBits.ipynb)

## Big O

| | Örnek |
|---|---|
| O(1) | Map'ten okuma, dizide indeks |
| O(log n) | Binary search, sayının basamakları |
| O(n) | Tek döngü |
| O(n log n) | Sıralama |
| O(n^2) | İç içe iki döngü |
| O(2^n) | Düz recursive Fibonacci |

n yaklaşık 10^5 ise O(n^2) büyük ihtimalle süreyi aşar.

## Sık yapılan hatalar

- En büyük değeri 0'dan başlatmak, sayılar negatif olabilir: [643. Maximum Average Subarray I](643_MaximumAverageSubarrayI.ipynb)
- `if x` yazıp 0'ı atlamak, `x is None` yazılmalı: [414. Third Maximum Number](414_ThirdMaximumNumber.ipynb)
- Toplamada son carry'yi unutmak: [415. Add Strings](415_AddStrings.ipynb)
- `zip` kısa olanda durur, uzunlukları önce karşılaştır: [290. Word Pattern](290_WordPattern.ipynb)
- Döngü bitince son grubu saymayı unutmak: [485. Max Consecutive Ones](485_MaxConsecutiveOnes.ipynb), [557. Reverse Words in a String III](557_ReverseWordsInAStringIII.ipynb)
- 0 ve negatif sayıları kontrol etmemek: [326. Power of Three](326_PowerOfThree.ipynb), [231. Power of Two](231_PowerOfTwo.ipynb)

## Mülakatta

- Koda başlamadan girdiyi sor: boş olabilir mi, sıralı mı, negatif var mı, tekrar var mı?
- Önce brute force'u ve karmaşıklığını söyle, sonra iyileştir.
- Yazarken ne yaptığını anlat.
- Bitince küçük bir örneği elle çalıştır, sonra uç durumları dene.
- Sonda zaman ve yer karmaşıklığını söyle.

## Kategoriler

- **Array:** [1929](1929_ConcatenationOfArray.ipynb), [1480](1480_RunningSumOf1dArray.ipynb), [1431](1431_KidsWithTheGreatestNumberOfCandies.ipynb), [1672](1672_RichestCustomerWealth.ipynb), [485](485_MaxConsecutiveOnes.ipynb), [1365](1365_HowManyNumbersAreSmallerThanTheCurrentNumber.ipynb), [867](867_TransposeMatrix.ipynb), [724](724_FindPivotIndex.ipynb), [896](896_MonotonicArray.ipynb), [121](121_BestTimeToBuyAndSellStock.ipynb), [169](169_MajorityElement.ipynb), [414](414_ThirdMaximumNumber.ipynb), [448](448_FindAllNumbersDisappearedInAnArray.ipynb), [605](605_CanPlaceFlowers.ipynb), [118](118_PascalsTriangle.ipynb), [238](238_ProductOfArrayExceptSelf.ipynb)
- **String:** [709](709_ToLowerCase.ipynb), [1108](1108_DefangingAnIPAddress.ipynb), [1678](1678_GoalParserInterpretation.ipynb), [1221](1221_SplitAStringInBalancedStrings.ipynb), [1768](1768_MergeStringsAlternately.ipynb), [434](434_NumberOfSegmentsInAString.ipynb), [520](520_DetectCapital.ipynb), [557](557_ReverseWordsInAStringIII.ipynb), [796](796_RotateString.ipynb), [28](28_FindTheIndexOfTheFirstOccurrenceInAString.ipynb), [415](415_AddStrings.ipynb), [459](459_RepeatedSubstringPattern.ipynb)
- **Hash Table:** [217](217_ContainsDuplicate.ipynb), [771](771_JewelsAndStones.ipynb), [242](242_ValidAnagram.ipynb), [383](383_RansomNote.ipynb), [387](387_FirstUniqueCharacterInAString.ipynb), [349](349_IntersectionOfTwoArrays.ipynb), [1207](1207_UniqueNumberOfOccurrences.ipynb), [205](205_IsomorphicStrings.ipynb), [290](290_WordPattern.ipynb), [409](409_LongestPalindrome.ipynb), [49](49_GroupAnagrams.ipynb)
- **Two Pointers:** [344](344_ReverseString.ipynb), [125](125_ValidPalindrome.ipynb), [283](283_MoveZeroes.ipynb), [392](392_IsSubsequence.ipynb), [345](345_ReverseVowelsOfAString.ipynb), [977](977_SquaresOfASortedArray.ipynb), [88](88_MergeSortedArray.ipynb), [680](680_ValidPalindromeII.ipynb), [11](11_ContainerWithMostWater.ipynb)
- **Sliding Window:** [1876](1876_SubstringsOfSizeThreeWithDistinctCharacters.ipynb), [643](643_MaximumAverageSubarrayI.ipynb), [1984](1984_MinimumDifferenceBetweenHighestAndLowestOfKScores.ipynb), [2379](2379_MinimumRecolorsToGetKConsecutiveBlackBlocks.ipynb), [219](219_ContainsDuplicateII.ipynb), [3](3_LongestSubstringWithoutRepeatingCharacters.ipynb)
- **Stack / Queue:** [682](682_BaseballGame.ipynb), [1614](1614_MaximumNestingDepthOfTheParentheses.ipynb), [1047](1047_RemoveAllAdjacentDuplicatesInString.ipynb), [844](844_BackspaceStringCompare.ipynb), [933](933_NumberOfRecentCalls.ipynb), [232](232_ImplementQueueUsingStacks.ipynb), [225](225_ImplementStackUsingQueues.ipynb), [496](496_NextGreaterElementI.ipynb), [739](739_DailyTemperatures.ipynb)
- **Linked List:** [876](876_MiddleOfTheLinkedList.ipynb), [1290](1290_ConvertBinaryNumberInALinkedListToInteger.ipynb), [206](206_ReverseLinkedList.ipynb), [83](83_RemoveDuplicatesFromSortedList.ipynb), [203](203_RemoveLinkedListElements.ipynb), [141](141_LinkedListCycle.ipynb), [160](160_IntersectionOfTwoLinkedLists.ipynb), [234](234_PalindromeLinkedList.ipynb), [19](19_RemoveNthNodeFromEndOfList.ipynb)
- **Binary Search:** [704](704_BinarySearch.ipynb), [374](374_GuessNumberHigherOrLower.ipynb), [278](278_FirstBadVersion.ipynb), [367](367_ValidPerfectSquare.ipynb), [441](441_ArrangingCoins.ipynb), [744](744_FindSmallestLetterGreaterThanTarget.ipynb), [1539](1539_KthMissingPositiveNumber.ipynb), [33](33_SearchInRotatedSortedArray.ipynb)
- **Binary Tree:** [104](104_MaximumDepthOfBinaryTree.ipynb), [226](226_InvertBinaryTree.ipynb), [100](100_SameTree.ipynb), [94](94_BinaryTreeInorderTraversal.ipynb), [700](700_SearchInABinarySearchTree.ipynb), [101](101_SymmetricTree.ipynb), [112](112_PathSum.ipynb), [637](637_AverageOfLevelsInBinaryTree.ipynb), [543](543_DiameterOfBinaryTree.ipynb), [110](110_BalancedBinaryTree.ipynb), [98](98_ValidateBinarySearchTree.ipynb)
- **Graph:** [200](200_NumberOfIslands.ipynb)
- **Math:** [412](412_FizzBuzz.ipynb), [1281](1281_SubtractTheProductAndSumOfDigitsOfAnInteger.ipynb), [258](258_AddDigits.ipynb), [326](326_PowerOfThree.ipynb), [263](263_UglyNumber.ipynb), [171](171_ExcelSheetColumnNumber.ipynb), [202](202_HappyNumber.ipynb)
- **Bit Manipulation:** [136](136_SingleNumber.ipynb), [191](191_NumberOf1Bits.ipynb), [231](231_PowerOfTwo.ipynb), [461](461_HammingDistance.ipynb), [268](268_MissingNumber.ipynb)
- **Dynamic Programming:** [509](509_FibonacciNumber.ipynb), [1137](1137_NThTribonacciNumber.ipynb), [70](70_ClimbingStairs.ipynb), [746](746_MinCostClimbingStairs.ipynb), [338](338_CountingBits.ipynb), [198](198_HouseRobber.ipynb)

## Tekrar Takibi

| Problem | İlk Tekrar | 3. Gün | 7. Gün | 14. Gün | 30. Gün |
|---------|------------|--------|--------|---------|---------|
| [1929. Concatenation of Array](1929_ConcatenationOfArray.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1480. Running Sum of 1d Array](1480_RunningSumOf1dArray.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1431. Kids With the Greatest Number of Candies](1431_KidsWithTheGreatestNumberOfCandies.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1672. Richest Customer Wealth](1672_RichestCustomerWealth.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [485. Max Consecutive Ones](485_MaxConsecutiveOnes.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1365. How Many Numbers Are Smaller Than the Current Number](1365_HowManyNumbersAreSmallerThanTheCurrentNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [867. Transpose Matrix](867_TransposeMatrix.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [724. Find Pivot Index](724_FindPivotIndex.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [896. Monotonic Array](896_MonotonicArray.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [121. Best Time to Buy and Sell Stock](121_BestTimeToBuyAndSellStock.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [169. Majority Element](169_MajorityElement.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [414. Third Maximum Number](414_ThirdMaximumNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [448. Find All Numbers Disappeared in an Array](448_FindAllNumbersDisappearedInAnArray.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [605. Can Place Flowers](605_CanPlaceFlowers.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [118. Pascal's Triangle](118_PascalsTriangle.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [709. To Lower Case](709_ToLowerCase.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1108. Defanging an IP Address](1108_DefangingAnIPAddress.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1678. Goal Parser Interpretation](1678_GoalParserInterpretation.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1221. Split a String in Balanced Strings](1221_SplitAStringInBalancedStrings.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1768. Merge Strings Alternately](1768_MergeStringsAlternately.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [434. Number of Segments in a String](434_NumberOfSegmentsInAString.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [520. Detect Capital](520_DetectCapital.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [557. Reverse Words in a String III](557_ReverseWordsInAStringIII.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [796. Rotate String](796_RotateString.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [28. Find the Index of the First Occurrence in a String](28_FindTheIndexOfTheFirstOccurrenceInAString.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [415. Add Strings](415_AddStrings.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [459. Repeated Substring Pattern](459_RepeatedSubstringPattern.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [217. Contains Duplicate](217_ContainsDuplicate.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [771. Jewels and Stones](771_JewelsAndStones.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [242. Valid Anagram](242_ValidAnagram.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [383. Ransom Note](383_RansomNote.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [387. First Unique Character in a String](387_FirstUniqueCharacterInAString.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [349. Intersection of Two Arrays](349_IntersectionOfTwoArrays.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1207. Unique Number of Occurrences](1207_UniqueNumberOfOccurrences.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [205. Isomorphic Strings](205_IsomorphicStrings.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [290. Word Pattern](290_WordPattern.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [409. Longest Palindrome](409_LongestPalindrome.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [344. Reverse String](344_ReverseString.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [125. Valid Palindrome](125_ValidPalindrome.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [283. Move Zeroes](283_MoveZeroes.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [392. Is Subsequence](392_IsSubsequence.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [345. Reverse Vowels of a String](345_ReverseVowelsOfAString.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [977. Squares of a Sorted Array](977_SquaresOfASortedArray.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [88. Merge Sorted Array](88_MergeSortedArray.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [680. Valid Palindrome II](680_ValidPalindromeII.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1876. Substrings of Size Three with Distinct Characters](1876_SubstringsOfSizeThreeWithDistinctCharacters.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [643. Maximum Average Subarray I](643_MaximumAverageSubarrayI.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1984. Minimum Difference Between Highest and Lowest of K Scores](1984_MinimumDifferenceBetweenHighestAndLowestOfKScores.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [2379. Minimum Recolors to Get K Consecutive Black Blocks](2379_MinimumRecolorsToGetKConsecutiveBlackBlocks.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [219. Contains Duplicate II](219_ContainsDuplicateII.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [682. Baseball Game](682_BaseballGame.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1614. Maximum Nesting Depth of the Parentheses](1614_MaximumNestingDepthOfTheParentheses.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1047. Remove All Adjacent Duplicates In String](1047_RemoveAllAdjacentDuplicatesInString.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [844. Backspace String Compare](844_BackspaceStringCompare.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [933. Number of Recent Calls](933_NumberOfRecentCalls.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [232. Implement Queue using Stacks](232_ImplementQueueUsingStacks.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [225. Implement Stack using Queues](225_ImplementStackUsingQueues.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [496. Next Greater Element I](496_NextGreaterElementI.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [876. Middle of the Linked List](876_MiddleOfTheLinkedList.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1290. Convert Binary Number in a Linked List to Integer](1290_ConvertBinaryNumberInALinkedListToInteger.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [206. Reverse Linked List](206_ReverseLinkedList.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [83. Remove Duplicates from Sorted List](83_RemoveDuplicatesFromSortedList.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [203. Remove Linked List Elements](203_RemoveLinkedListElements.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [141. Linked List Cycle](141_LinkedListCycle.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [160. Intersection of Two Linked Lists](160_IntersectionOfTwoLinkedLists.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [234. Palindrome Linked List](234_PalindromeLinkedList.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [704. Binary Search](704_BinarySearch.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [374. Guess Number Higher or Lower](374_GuessNumberHigherOrLower.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [278. First Bad Version](278_FirstBadVersion.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [367. Valid Perfect Square](367_ValidPerfectSquare.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [441. Arranging Coins](441_ArrangingCoins.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [744. Find Smallest Letter Greater Than Target](744_FindSmallestLetterGreaterThanTarget.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1539. Kth Missing Positive Number](1539_KthMissingPositiveNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [104. Maximum Depth of Binary Tree](104_MaximumDepthOfBinaryTree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [226. Invert Binary Tree](226_InvertBinaryTree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [100. Same Tree](100_SameTree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [94. Binary Tree Inorder Traversal](94_BinaryTreeInorderTraversal.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [700. Search in a Binary Search Tree](700_SearchInABinarySearchTree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [101. Symmetric Tree](101_SymmetricTree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [112. Path Sum](112_PathSum.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [637. Average of Levels in Binary Tree](637_AverageOfLevelsInBinaryTree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [543. Diameter of Binary Tree](543_DiameterOfBinaryTree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [110. Balanced Binary Tree](110_BalancedBinaryTree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [412. Fizz Buzz](412_FizzBuzz.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1281. Subtract the Product and Sum of Digits of an Integer](1281_SubtractTheProductAndSumOfDigitsOfAnInteger.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [258. Add Digits](258_AddDigits.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [326. Power of Three](326_PowerOfThree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [263. Ugly Number](263_UglyNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [171. Excel Sheet Column Number](171_ExcelSheetColumnNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [202. Happy Number](202_HappyNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [136. Single Number](136_SingleNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [191. Number of 1 Bits](191_NumberOf1Bits.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [231. Power of Two](231_PowerOfTwo.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [461. Hamming Distance](461_HammingDistance.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [268. Missing Number](268_MissingNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [509. Fibonacci Number](509_FibonacciNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [1137. N-th Tribonacci Number](1137_NThTribonacciNumber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [70. Climbing Stairs](70_ClimbingStairs.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [746. Min Cost Climbing Stairs](746_MinCostClimbingStairs.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [338. Counting Bits](338_CountingBits.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [238. Product of Array Except Self](238_ProductOfArrayExceptSelf.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [49. Group Anagrams](49_GroupAnagrams.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [198. House Robber](198_HouseRobber.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [11. Container With Most Water](11_ContainerWithMostWater.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [3. Longest Substring Without Repeating Characters](3_LongestSubstringWithoutRepeatingCharacters.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [19. Remove Nth Node From End of List](19_RemoveNthNodeFromEndOfList.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [739. Daily Temperatures](739_DailyTemperatures.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [98. Validate Binary Search Tree](98_ValidateBinarySearchTree.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [33. Search in Rotated Sorted Array](33_SearchInRotatedSortedArray.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
| [200. Number of Islands](200_NumberOfIslands.ipynb) | ☐ | ☐ | ☐ | ☐ | ☐ |
