# 48.-Recursive-Insertion-Sort-Ascending-Order-
def rec_insertion_sort(collection, n):
    if n <= 1:
        return
    rec_insertion_sort(collection, n - 1)
    insert_next(collection, n - 1)

def insert_next(collection, index):
    if index <= 0 or collection[index - 1] <= collection[index]:
        return
    collection[index - 1], collection[index] = collection[index], collection[index - 1]
    insert_next(collection, index - 1)

nums = [4, 3, 5, 1, 2]
print("Original list:", nums)
rec_insertion_sort(nums, len(nums))
print("Sorted list:", nums)
