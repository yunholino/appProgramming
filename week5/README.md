import 'package:flutter/material.dart';

void main() {
  runApp(const TodoApp());
}

class TodoApp extends StatelessWidget {
  const TodoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'State Management Demo',
      theme: ThemeData(primarySwatch: Colors.blue, useMaterial3: true),
      home: const TodoListScreen(),
    );
  }
}

class Todo {
  final String id;
  final String title;
  bool isCompleted;

  Todo({required this.id, required this.title, this.isCompleted = false});
}

class TodoListScreen extends StatefulWidget {
  const TodoListScreen({super.key});

  @override
  State<TodoListScreen> createState() => _TodoListScreenState();
}

class _TodoListScreenState extends State<TodoListScreen> {
  // 1. 원본 상태 (State of Record)
  final List<Todo> _todos = [
    Todo(id: '1', title: 'Flutter 상태 관리 이해하기'),
    Todo(id: '2', title: 'CONTEXT_PACKET.md 작성하기'),
    Todo(id: '3', title: 'flutter analyze 검증하기'),
  ];

  // 2. 계산된 상태 (Derived State - 중복 저장 없음)
  int get totalCount => _todos.length;
  int get completedCount => _todos.where((t) => t.isCompleted).length;
  int get remainingCount => totalCount - completedCount;

  // 3. 상태 변경 이벤트
  void _toggleTodo(String id) {
    setState(() {
      final todo = _todos.firstWhere((t) => t.id == id);
      todo.isCompleted = !todo.isCompleted;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('할 일 목록 (상태 실습)')),
      body: Column(
        children: [
          // 상단 현황판 (계산된 상태 표시)
          Container(
            padding: const EdgeInsets.all(16.0),
            color: Colors.blue.shade50,
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceAround,
              children: [
                Text(
                  '전체: $totalCount개',
                  style: const TextStyle(fontWeight: FontWeight.bold),
                ),
                Text(
                  '완료: $completedCount개',
                  style: const TextStyle(
                    color: Colors.green,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                Text(
                  '남음: $remainingCount개',
                  style: const TextStyle(
                    color: Colors.orange,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ],
            ),
          ),
          // 목록 영역 (이벤트 발생 영역)
          Expanded(
            child: ListView.builder(
              itemCount: _todos.length,
              itemBuilder: (context, index) {
                final todo = _todos[index];
                return ListTile(
                  leading: Checkbox(
                    value: todo.isCompleted,
                    onChanged: (_) => _toggleTodo(todo.id),
                  ),
                  title: Text(
                    todo.title,
                    style: TextStyle(
                      decoration: todo.isCompleted
                          ? TextDecoration.lineThrough
                          : TextDecoration.none,
                      color: todo.isCompleted ? Colors.grey : Colors.black,
                    ),
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
1. 누가 상태를 소유하는가?
//_TodoListScreenState 클래스가 상태를 가지고 있습니다.
체크박스나 리스트 목록 자체는 단순 화면 출력용이고, 실질적인 데이터(_todos 리스트)는 상위 화면의 State에서 한꺼번에 관리합니다.

2. AI에게 어떤 자료를 왜 제공했는가?
//체크박스를 누를 때마다 카운트 변수도 일일이 올려주고 내려줘야 해 버그가 나기 쉽기에 
할 일 목록의 체크 여부만 보고 계산하라"는 조건을 명확히 제시했습니다.

3. 실행 증거가 어느 인수 조건을 확인하는가?
//flutter analyze 검사 결과: 문법 오류나 불필요한 경고 없이 코드가 깨끗하게 작성되었는지 확인했습니다.

4. 다음 수정에 무엇을 다시 읽어야 하는가?
//작성해둔 과제 명세서(CONTEXT_PACKET.md) 파일을 가장 먼저 읽어야 합니다.
나중에 기능을 추가하거나 코드를 고칠 때, 당장 편하자고 카운트 변수를 따로 만들어버리거나 원본 데이터 구조를 깨뜨릴 수 있습니다.
