graph = {
    1: [2, 3],
    2: [4, 5],
    3: [6, 7],
    4: [],
    5: [],
    6: [],
    7: []
}

def bfs(graph, start):

    visited = []
    queue = []

    visited.append(start)
    queue.append(start)

    while len(queue) > 0:

        current = queue.pop(0)

        print(current)

        for i in graph[current]:

            if i not in visited:
                visited.append(i)
                queue.append(i)

def dfs(graph, start):

    visited = []
    stack = []

    stack.append(start)

    while len(stack) > 0:

        current = stack.pop()

        if current not in visited:

            print(current)
            visited.append(current)

            for i in graph[current]:
                stack.append(i)

print("BFS")
bfs(graph, 1)

print("DFS")
dfs(graph, 1)
