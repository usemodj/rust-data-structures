# 레드-블랙 트리

## 삽입 상태 다이어그램

![빈 왼쪽 치우침 레드-블랙 트리에 10, 20, 30, 15를 순서대로 삽입한 뒤의 색과 트리 구조](/assets/red-black-tree.svg)

그림의 `B`는 검정, `R`은 빨강입니다. 각 상태는 삽입 후 회전·색상 변경과 루트 복구까지 끝난 모습이며, 빈 자식 `NIL`은 생략했습니다.

### 그림 단계별 읽기

- `10`을 삽입하면 새 노드가 루트가 되고 검정이 됩니다.
- `20`을 삽입하면 `10`의 오른쪽 빨강 링크가 생깁니다. 왼쪽 회전 후 `20B`의 왼쪽에 `10R`이 옵니다.
- `30`을 삽입하면 `20`의 양쪽 자식이 빨강이므로 색을 뒤집습니다. 마지막에 루트를 검정으로 만들어 `20B` 아래 `10B`, `30B`가 됩니다.
- `15`는 `10`의 오른쪽에 빨강으로 추가됩니다. `10`에서 왼쪽 회전하여 왼쪽 부분 트리가 `15B`와 그 왼쪽 자식 `10R`이 됩니다.
- 마지막 트리의 중위 순회는 `10 → 15 → 20 → 30`입니다. `20 → 15 → 10 → NIL`과 `20 → 30 → NIL`은 `NIL`을 포함해 검정 노드가 각각 세 개입니다.

## 개념과 불변식

레드-블랙 트리는 이진 탐색 트리(BST)에 색상 규칙을 더한 균형 트리입니다. 왼쪽 부분 트리의 모든 키는 부모보다 작고, 오른쪽 부분 트리의 모든 키는 부모보다 큽니다. 일반 BST는 정렬된 순서로 삽입하면 한쪽으로 길어질 수 있지만, 레드-블랙 트리는 회전과 색상 변경으로 높이를 제한합니다.

- 각 실제 노드는 빨강 또는 검정입니다.
- 루트와 모든 빈 자식 `NIL`은 검정입니다. 아래 코드에서 `NIL`은 별도 노드가 아닌 `None`입니다.
- 빨강 노드의 자식은 모두 검정입니다. 빨강 노드가 연속되면 안 됩니다.
- 한 노드에서 자손 `NIL`까지 가는 모든 경로의 검정 노드 수, 즉 검정 높이가 같습니다.

경로에서 빨강은 연속될 수 없고 검정 높이는 같으므로 최장 경로 길이는 최단 경로의 두 배를 넘지 않습니다. 노드 수가 `n`이면 트리 높이는 `O(log(n + 1))`입니다. `NIL`을 검정 높이에 포함하는지 여부는 정의에 따라 다를 수 있지만, 모든 경로에서 같은 기준을 써야 합니다. 이 문서와 테스트는 `NIL`을 한 개로 셉니다.

## 이 예제: 왼쪽 치우침 레드-블랙 트리

아래 코드는 **LLRB(left-leaning red-black tree)** 변형입니다. 삽입·삭제가 끝나면 일반 레드-블랙 규칙 외에 빨강 링크가 오른쪽으로 기울지 않도록 합니다. 일반 레드-블랙 트리는 오른쪽 빨강 링크도 허용하므로, 다른 구현과 노드 모양이나 단계가 달라도 불변식을 만족할 수 있습니다.

| 연산 | 수행 방식 | 시간 |
| --- | --- | --- |
| `insert(key)` | BST 위치에 빨강 노드를 넣고 되돌아오며 균형을 복구 | 최악 `O(log(n + 1))` |
| `contains(key)` | 크기 비교로 한쪽 부분 트리만 탐색 | 최악 `O(log(n + 1))` |
| `remove(key)` | 미리 검색한 뒤 내려가며 삭제하고 복구 | 최악 `O(log(n + 1))` |
| `inorder()` | 왼쪽, 현재, 오른쪽 순서로 모든 키 방문 | `O(n)` |

`insert`는 새 키를 넣었을 때만 `true`, `remove`는 실제로 삭제했을 때만 `true`를 반환합니다. 중복 키는 저장하지 않고, 없는 키의 삭제는 트리를 바꾸지 않습니다. 이 예제는 `i32` 키 집합이며 키에 연결된 값이나 중복 개수는 저장하지 않습니다.

## 회전과 색상 변경

왼쪽 회전은 오른쪽 자식을 부분 트리의 새 루트로 올리고 기존 루트를 그 왼쪽으로 내립니다. 오른쪽 회전은 반대입니다. 중간 부분 트리를 알맞게 옮기므로 키의 중위 순서는 바뀌지 않습니다. 예제의 회전 함수는 올라가는 노드에 기존 루트의 색을 넘기고 내려가는 노드를 빨강으로 만듭니다.

### `rotate_left`와 `rotate_right` 동작

![왼쪽 회전과 오른쪽 회전의 전후 트리 구조, 가운데 부분 트리 B의 이동 및 노드 색상 변화](/assets/red-black-tree-rotations.svg)

그림의 삼각형 `A`, `B`, `C`는 각각 부분 트리이며 비어 있을 수도 있습니다. 노드에 붙은 `B`는 검정, `R`은 빨강을 뜻합니다. 그림은 검정 루트와 빨강 자식을 회전하는 예시로, 회전 함수 자체가 호출될 때 필요한 자식이 있어야 합니다.

- `rotate_left(20)`: 오른쪽 자식 `40`을 올리고, `40`의 왼쪽 부분 트리 `B`를 `20`의 오른쪽으로 옮깁니다. 그다음 `20`을 `40`의 왼쪽에 연결합니다.
- `rotate_right(40)`: 왼쪽 자식 `20`을 올리고, `20`의 오른쪽 부분 트리 `B`를 `40`의 왼쪽으로 옮깁니다. 그다음 `40`을 `20`의 오른쪽에 연결합니다.
- 두 함수 모두 올라가는 노드에 기존 루트의 색을 전달하고 기존 루트를 빨강으로 만듭니다. 그림에서는 새 루트가 검정이 됩니다. 회전 전후 중위 순서는 `A → 20 → B → 40 → C`로 같습니다.

색상 뒤집기는 부분 트리 루트와 두 자식의 색을 각각 반전합니다. 삽입에서는 양쪽 빨강 링크를 분리하고, 삭제에서는 내려갈 방향에 빨강 링크를 빌려주는 데 사용합니다. **회전이나 색상 변경 한 단계만 떼어 보면 일시적으로 규칙이 깨질 수 있으며, 복구가 끝난 결과를 검사해야 합니다.**

삽입 후 되돌아오는 각 부분 트리에서 이 예제는 다음 순서로 보정합니다.

- 오른쪽만 빨강이면 왼쪽 회전해 빨강 링크를 왼쪽으로 옮깁니다.
- 왼쪽과 왼쪽의 왼쪽이 연속 빨강이면 오른쪽 회전합니다.
- 양쪽 자식이 모두 빨강이면 색을 뒤집습니다.
- 전체 삽입이 끝나면 루트를 검정으로 만듭니다.

### `insert` 동작 다이어그램

![10과 20이 있는 트리에 30을 삽입하고 색을 뒤집어 루트를 복구하는 과정](/assets/red-black-tree-insert.svg)

1. `contains(30)`으로 중복이 없는 것을 확인하고, `20`의 오른쪽 빈 위치까지 내려갑니다. 이미 존재하는 키라면 트리를 바꾸지 않고 `false`를 반환합니다.
2. `insert_at`이 새 노드 `30R`을 만듭니다. 돌아오는 길에 `20`의 양쪽 자식이 빨강이므로 `flip_colors`를 호출합니다.
3. `20R`과 두 검정 자식이 된 뒤, 공개 `insert`가 루트를 `20B`로 복구하고 길이를 늘려 `true`를 반환합니다. 이 예시에서는 회전이 필요하지 않습니다.

## 예시로 보는 전체 상태 변화

| 단계 | 연산 | 완료 후 구조 (`키색(왼쪽, 오른쪽)`, `·`는 빈 자식) | 중위 순회 |
| --- | --- | --- | --- |
| 시작 | 빈 트리 | `·` | `[]` |
| 1 | `insert(10)` | `10B(·, ·)` | `[10]` |
| 2 | `insert(20)` | `20B(10R, ·)` | `[10, 20]` |
| 3 | `insert(30)` | `20B(10B, 30B)` | `[10, 20, 30]` |
| 4 | `insert(15)` | `20B(15B(10R, ·), 30B)` | `[10, 15, 20, 30]` |
| 5 | `remove(10)` | `20B(15B, 30B)` | `[15, 20, 30]` |

5단계에서는 삭제할 `10`이 빨강 리프여서 제거한 뒤에도 `15`의 양쪽 검정 높이가 같습니다. 실제 코드는 삭제 전에 루트를 임시로 빨강으로 바꿀 수 있고, 연산이 끝난 뒤 다시 검정으로 만듭니다. `contains(15)`는 `true`, `contains(10)`은 `false`입니다.

## 삭제가 균형을 유지하는 방법

검정 노드를 단순히 없애면 해당 경로의 검정 높이가 줄어들 수 있습니다. 이 구현은 먼저 `contains`로 키가 있는지 확인합니다. 없는 키를 위해 트리 색이나 모양을 바꾸지 않기 위해서입니다.

삭제할 키를 향해 내려가기 전에 필요한 경우 `move_red_left` 또는 `move_red_right`로 색을 바꾸고 회전합니다. 이 함수들은 내려갈 쪽에 빨강을 옮겨 삭제 중 검정 높이가 부족해지는 상황을 처리합니다. 두 자식이 있는 노드를 삭제할 때는 오른쪽 부분 트리의 최소 키로 현재 키를 바꾼 뒤 그 최소 노드를 삭제합니다. 재귀에서 돌아올 때 `balance`로 오른쪽 빨강 링크, 연속된 왼쪽 빨강 링크, 양쪽 빨강 링크를 정리하고 마지막에 루트를 검정으로 복구합니다.

이 방식은 일반적인 부모·삼촌·형제 중심의 레드-블랙 트리 삭제 설명과 단계가 다릅니다. 둘은 같은 불변식을 지키지만, 아래 함수와 다이어그램은 **LLRB 방식**의 결과를 기준으로 읽어야 합니다.

### `remove` 동작 다이어그램

![검정 20의 두 검정 자식 중 10을 삭제하며 색을 바꾸고 왼쪽 회전으로 균형을 복구하는 과정](/assets/red-black-tree-remove.svg)

위 `insert(30)` 그림의 최종 트리에서 `remove(10)`을 실행합니다.

1. `contains(10)`으로 키가 있는지 확인합니다. 없는 키라면 구조와 길이를 바꾸지 않고 `false`를 반환합니다. 여기서는 루트의 두 자식이 검정이므로 내려가기 전에 루트를 임시로 빨강으로 바꿉니다.
2. 왼쪽 자식과 그 왼쪽 자식이 검정이므로 `move_red_left(20)`가 색을 뒤집습니다. 이 예시에서는 오른쪽 자식의 왼쪽이 빨강이 아니므로 추가 회전은 없습니다.
3. 빨강 리프 `10`을 삭제하고 돌아옵니다. 남은 오른쪽 빨강 링크를 `balance`에서 왼쪽 회전으로 바로잡습니다.
4. 공개 `remove`가 루트를 검정으로 복구하고 길이를 줄여 `true`를 반환합니다. 결과는 `30B(20R, ·)`입니다.

## 예제 함수 설명

- `is_red`, `left_child_is_red`: 빈 링크는 검정으로 취급하고 필요한 빨강 링크를 확인합니다.
- `rotate_left`, `rotate_right`: 자식과 연결을 이동하고 색을 전달합니다. 호출 지점에서 회전에 필요한 자식이 존재해야 합니다.
- `flip_colors`: 현재 노드와 두 자식의 색을 반전합니다. 두 자식이 있어야 하는 내부 연산입니다.
- `insert_at`, `balance`: 각각 삽입과 삭제 복귀 중 부분 트리를 복구합니다.
- `move_red_left`, `move_red_right`: 삭제 경로에 빨강 링크를 옮기는 내부 연산입니다.
- `delete_min`, `delete_at`: 최소 노드와 지정 키를 삭제합니다. 공개 `remove`가 존재 여부를 먼저 확인하므로 내부 삭제는 키가 존재하는 경로만 따라갑니다.
- `insert`, `remove`, `contains`, `inorder`: 호출자가 사용하는 집합 연산입니다. `len`은 실제로 저장된 서로 다른 키의 개수입니다.
- `main`: 위 표의 삽입과 삭제를 실행합니다. 테스트는 BST 순서, 검정 높이, 빨강 링크와 표준 `BTreeSet` 결과를 비교합니다.

## 실행 가능한 Rust 예제와 테스트

```rust
use std::cmp::Ordering;

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum Color {
    Red,
    Black,
}

type Link = Option<Box<Node>>;

struct Node {
    key: i32,
    color: Color,
    left: Link,
    right: Link,
}

struct RedBlackTree {
    root: Link,
    len: usize,
}

fn is_red(link: &Link) -> bool {
    link.as_ref().is_some_and(|node| node.color == Color::Red)
}

fn left_child_is_red(link: &Link) -> bool {
    link.as_ref().is_some_and(|node| is_red(&node.left))
}

fn toggle(color: Color) -> Color {
    match color {
        Color::Red => Color::Black,
        Color::Black => Color::Red,
    }
}

fn rotate_left(mut node: Box<Node>) -> Box<Node> {
    let mut pivot = node.right.take().expect("왼쪽 회전에는 오른쪽 자식이 필요합니다");
    node.right = pivot.left.take();
    pivot.color = node.color;
    node.color = Color::Red;
    pivot.left = Some(node);
    pivot
}

fn rotate_right(mut node: Box<Node>) -> Box<Node> {
    let mut pivot = node.left.take().expect("오른쪽 회전에는 왼쪽 자식이 필요합니다");
    node.left = pivot.right.take();
    pivot.color = node.color;
    node.color = Color::Red;
    pivot.right = Some(node);
    pivot
}

fn flip_colors(node: &mut Node) {
    node.color = toggle(node.color);
    let left = node.left.as_mut().expect("색 변경에는 왼쪽 자식이 필요합니다");
    left.color = toggle(left.color);
    let right = node.right.as_mut().expect("색 변경에는 오른쪽 자식이 필요합니다");
    right.color = toggle(right.color);
}

fn insert_at(link: Link, key: i32) -> Box<Node> {
    let mut node = match link {
        Some(node) => node,
        None => return Box::new(Node {
            key,
            color: Color::Red,
            left: None,
            right: None,
        }),
    };
    match key.cmp(&node.key) {
        Ordering::Less => node.left = Some(insert_at(node.left.take(), key)),
        Ordering::Greater => node.right = Some(insert_at(node.right.take(), key)),
        Ordering::Equal => return node,
    }
    if is_red(&node.right) && !is_red(&node.left) {
        node = rotate_left(node);
    }
    if is_red(&node.left) && left_child_is_red(&node.left) {
        node = rotate_right(node);
    }
    if is_red(&node.left) && is_red(&node.right) {
        flip_colors(&mut node);
    }
    node
}

fn move_red_left(mut node: Box<Node>) -> Box<Node> {
    flip_colors(&mut node);
    if left_child_is_red(&node.right) {
        let right = node.right.take().expect("오른쪽 자식이 필요합니다");
        node.right = Some(rotate_right(right));
        node = rotate_left(node);
        flip_colors(&mut node);
    }
    node
}

fn move_red_right(mut node: Box<Node>) -> Box<Node> {
    flip_colors(&mut node);
    if left_child_is_red(&node.left) {
        node = rotate_right(node);
        flip_colors(&mut node);
    }
    node
}

fn balance(mut node: Box<Node>) -> Box<Node> {
    if is_red(&node.right) {
        node = rotate_left(node);
    }
    if is_red(&node.left) && left_child_is_red(&node.left) {
        node = rotate_right(node);
    }
    if is_red(&node.left) && is_red(&node.right) {
        flip_colors(&mut node);
    }
    node
}

fn delete_min(mut node: Box<Node>) -> Link {
    node.left.as_ref()?;
    if !is_red(&node.left) && !left_child_is_red(&node.left) {
        node = move_red_left(node);
    }
    let left = node.left.take().expect("최소 키 경로가 존재해야 합니다");
    node.left = delete_min(left);
    Some(balance(node))
}

fn min_key(mut node: &Node) -> i32 {
    while let Some(left) = &node.left {
        node = left;
    }
    node.key
}

fn delete_at(mut node: Box<Node>, key: i32) -> Link {
    if key < node.key {
        if !is_red(&node.left) && !left_child_is_red(&node.left) {
            node = move_red_left(node);
        }
        let left = node.left.take().expect("삭제할 키가 왼쪽에 있어야 합니다");
        node.left = delete_at(left, key);
    } else {
        if is_red(&node.left) {
            node = rotate_right(node);
        }
        if key == node.key && node.right.is_none() {
            return None;
        }
        if !is_red(&node.right) && !left_child_is_red(&node.right) {
            node = move_red_right(node);
        }
        if key == node.key {
            let right = node.right.take().expect("후속 키가 존재해야 합니다");
            node.key = min_key(&right);
            node.right = delete_min(right);
        } else {
            let right = node.right.take().expect("삭제할 키가 오른쪽에 있어야 합니다");
            node.right = delete_at(right, key);
        }
    }
    Some(balance(node))
}

impl RedBlackTree {
    fn new() -> Self {
        Self { root: None, len: 0 }
    }

    fn contains(&self, key: i32) -> bool {
        let mut current = self.root.as_deref();
        while let Some(node) = current {
            current = match key.cmp(&node.key) {
                Ordering::Less => node.left.as_deref(),
                Ordering::Greater => node.right.as_deref(),
                Ordering::Equal => return true,
            };
        }
        false
    }

    fn insert(&mut self, key: i32) -> bool {
        if self.contains(key) {
            return false;
        }
        let mut root = insert_at(self.root.take(), key);
        root.color = Color::Black;
        self.root = Some(root);
        self.len += 1;
        true
    }

    fn remove(&mut self, key: i32) -> bool {
        if !self.contains(key) {
            return false;
        }
        let mut root = self.root.take().expect("삭제할 키가 있는 트리는 비어 있지 않습니다");
        if !is_red(&root.left) && !is_red(&root.right) {
            root.color = Color::Red;
        }
        self.root = delete_at(root, key);
        if let Some(root) = &mut self.root {
            root.color = Color::Black;
        }
        self.len -= 1;
        true
    }

    fn inorder(&self) -> Vec<i32> {
        fn visit(link: &Link, output: &mut Vec<i32>) {
            if let Some(node) = link {
                visit(&node.left, output);
                output.push(node.key);
                visit(&node.right, output);
            }
        }
        let mut output = Vec::with_capacity(self.len);
        visit(&self.root, &mut output);
        output
    }
}

fn main() {
    let mut tree = RedBlackTree::new();
    for key in [10, 20, 30, 15] {
        tree.insert(key);
    }
    println!("삽입 후: {:?}", tree.inorder());
    println!("10 삭제: {}", tree.remove(10));
    println!("삭제 후: {:?}", tree.inorder());
    println!("15 포함: {}", tree.contains(15));
    println!("10 포함: {}", tree.contains(10));
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::collections::BTreeSet;

    fn assert_invariants(tree: &RedBlackTree, expected: &BTreeSet<i32>) {
        fn visit(link: &Link, min: Option<i32>, max: Option<i32>, parent_red: bool) -> (usize, usize, usize) {
            let Some(node) = link else { return (1, 0, 0) };
            assert!(min.is_none_or(|bound| bound < node.key));
            assert!(max.is_none_or(|bound| node.key < bound));
            assert!(!(parent_red && node.color == Color::Red), "빨강 노드가 연속됩니다");
            assert!(!is_red(&node.right), "오른쪽 빨강 링크가 남았습니다");
            let (left_black, left_count, left_height) =
                visit(&node.left, min, Some(node.key), node.color == Color::Red);
            let (right_black, right_count, right_height) =
                visit(&node.right, Some(node.key), max, node.color == Color::Red);
            assert_eq!(left_black, right_black, "키 {}의 검정 높이가 다릅니다", node.key);
            (
                left_black + usize::from(node.color == Color::Black),
                left_count + right_count + 1,
                left_height.max(right_height) + 1,
            )
        }
        assert!(tree.root.as_ref().is_none_or(|root| root.color == Color::Black));
        let (_, count, height) = visit(&tree.root, None, None, false);
        assert_eq!(count, tree.len);
        assert_eq!(tree.inorder(), expected.iter().copied().collect::<Vec<_>>());
        let height_bound = 2 * (usize::BITS - (tree.len + 1).leading_zeros()) as usize;
        assert!(height <= height_bound);
    }

    fn shape(link: &Link) -> String {
        match link {
            None => "·".into(),
            Some(node) => format!(
                "{}{}({}, {})",
                node.key,
                if node.color == Color::Red { "R" } else { "B" },
                shape(&node.left),
                shape(&node.right)
            ),
        }
    }

    #[test]
    fn example_states_match_the_diagram_and_deletion() {
        let mut tree = RedBlackTree::new();
        let mut expected = BTreeSet::new();
        for (key, state) in [
            (10, "10B(·, ·)"),
            (20, "20B(10R(·, ·), ·)"),
            (30, "20B(10B(·, ·), 30B(·, ·))"),
            (15, "20B(15B(10R(·, ·), ·), 30B(·, ·))"),
        ] {
            assert!(tree.insert(key));
            expected.insert(key);
            assert_eq!(shape(&tree.root), state);
            assert_invariants(&tree, &expected);
        }
        assert!(tree.remove(10));
        expected.remove(&10);
        assert_eq!(shape(&tree.root), "20B(15B(·, ·), 30B(·, ·))");
        assert_invariants(&tree, &expected);
        assert!(tree.contains(15));
        assert!(!tree.contains(10));
    }

    #[test]
    fn insert_and_remove_diagram_steps_match_the_operations() {
        let mut tree = RedBlackTree::new();
        assert!(tree.insert(10));
        assert!(tree.insert(20));
        assert_eq!(shape(&tree.root), "20B(10R(·, ·), ·)");

        let mut staged = RedBlackTree::new();
        assert!(staged.insert(10));
        assert!(staged.insert(20));
        let mut root = staged.root.take();
        root.as_mut().unwrap().right = Some(insert_at(None, 30));
        assert_eq!(shape(&root), "20B(10R(·, ·), 30R(·, ·))");
        flip_colors(root.as_mut().unwrap());
        assert_eq!(shape(&root), "20R(10B(·, ·), 30B(·, ·))");
        root.as_mut().unwrap().color = Color::Black;
        assert!(tree.insert(30));
        assert_eq!(shape(&tree.root), shape(&root));

        root.as_mut().unwrap().color = Color::Red;
        root = Some(move_red_left(root.take().unwrap()));
        assert_eq!(shape(&root), "20B(10R(·, ·), 30R(·, ·))");
        let left = root.as_mut().unwrap().left.take().unwrap();
        root.as_mut().unwrap().left = delete_at(left, 10);
        assert_eq!(shape(&root), "20B(·, 30R(·, ·))");
        root = Some(balance(root.take().unwrap()));
        root.as_mut().unwrap().color = Color::Black;
        assert_eq!(shape(&root), "30B(20R(·, ·), ·)");
        assert!(tree.remove(10));
        assert_eq!(shape(&tree.root), shape(&root));
        assert_invariants(&tree, &BTreeSet::from([20, 30]));
    }

    #[test]
    fn empty_duplicates_and_extreme_keys() {
        let mut tree = RedBlackTree::new();
        assert!(!tree.remove(0));
        assert!(!tree.contains(0));
        for key in [i32::MIN, 0, i32::MAX] {
            assert!(tree.insert(key));
            assert!(!tree.insert(key));
        }
        let mut expected = BTreeSet::from([i32::MIN, 0, i32::MAX]);
        assert_invariants(&tree, &expected);
        for key in [0, i32::MIN, i32::MAX] {
            assert!(tree.remove(key));
            assert!(!tree.remove(key));
            expected.remove(&key);
            assert_invariants(&tree, &expected);
        }
    }

    #[test]
    fn ordered_insertions_and_deletions_stay_balanced() {
        for reverse in [false, true] {
            let mut tree = RedBlackTree::new();
            let mut expected = BTreeSet::new();
            for i in 0..256 {
                let key = if reverse { 255 - i } else { i };
                assert!(tree.insert(key));
                expected.insert(key);
                assert_invariants(&tree, &expected);
            }
            for i in 0..256 {
                let key = if reverse { i } else { 255 - i };
                assert!(tree.remove(key));
                expected.remove(&key);
                assert_invariants(&tree, &expected);
            }
        }
    }

    #[test]
    fn mixed_operations_match_btree_set_after_every_step() {
        let mut tree = RedBlackTree::new();
        let mut expected = BTreeSet::new();
        let mut state = 0x1234_5678_u32;
        for _ in 0..5000 {
            state = state.wrapping_mul(1664525).wrapping_add(1013904223);
            let key = ((state >> 8) % 121) as i32 - 60;
            if state & 1 == 0 {
                assert_eq!(tree.insert(key), expected.insert(key));
            } else {
                assert_eq!(tree.remove(key), expected.remove(&key));
            }
            assert_eq!(tree.contains(key), expected.contains(&key));
            assert_invariants(&tree, &expected);
        }
    }
}
```

실행 결과:

```text
삽입 후: [10, 15, 20, 30]
10 삭제: true
삭제 후: [15, 20, 30]
15 포함: true
10 포함: false
```

예제를 `red_black_tree.rs`로 저장한 뒤 `rustc red_black_tree.rs -o red_black_tree.exe`로 실행 파일을 만들 수 있습니다. 테스트는 `rustc --test red_black_tree.rs -o red_black_tree_tests.exe`로 빌드한 뒤 실행합니다.

## 활용과 선택 기준

키의 순서가 필요하고 삽입·삭제가 계속 일어나는 집합, 순서 기반 인덱스, 범위 탐색의 기반에 적합합니다. 다만 위 예제는 범위 탐색 API를 구현하지 않았습니다. 단순 포함 여부만 필요하고 순서가 불필요하다면 평균 `O(1)` 검색을 제공하는 `HashSet`이 더 간단할 수 있습니다. Rust 표준 라이브러리의 `BTreeSet`과 `BTreeMap`도 정렬된 집합·맵을 제공하지만 레드-블랙 트리가 아닌 B-트리 기반입니다.

이 구현의 노드 저장 공간은 `O(n)`, 재귀 삽입·삭제의 추가 호출 스택은 트리 높이에 비례하는 `O(log(n + 1))`입니다. `inorder()`는 결과 벡터 `O(n)`과 재귀 스택 `O(log(n + 1))`을 사용합니다. 교육용 구현이므로 동시성, 사용자 정의 비교자, 키에 연결된 값, 범위 순회는 제공하지 않습니다.

## 참고 자료

- [Rust Data Structures - Red-Black Tree](https://dev.to/arichyx/rust-data-structures-red-black-tree-pf4) — 일반 레드-블랙 트리의 규칙과 회전·삽입·삭제 개념
- [Rust 표준 라이브러리: `BTreeSet`](https://doc.rust-lang.org/std/collections/struct.BTreeSet.html)

위 글은 개념을 참고했으며, 이 문서의 LLRB 예제와 그림은 별도로 작성했습니다.
