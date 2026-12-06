import 'package:flutter/material.dart';

void main() {
  runApp(const StudyGoalApp());
}

class StudyGoalApp extends StatelessWidget {
  const StudyGoalApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Study Goal App',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
        useMaterial3: true,
      ),
      home: const StudyGoalPage(),
    );
  }
}

class StudyGoal {
  final String id;
  String title;
  bool isCompleted;

  StudyGoal({
    required this.id,
    required this.title,
    this.isCompleted = false,
  });
}

class StudyGoalPage extends StatefulWidget {
  const StudyGoalPage({super.key});

  @override
  State<StudyGoalPage> createState() => _StudyGoalPageState();
}

class _StudyGoalPageState extends State<StudyGoalPage> {
  final TextEditingController _controller = TextEditingController();
  final List<StudyGoal> _goals = [];
  String? _errorMessage;

  void _addGoal() {
    final text = _controller.text.trim();
    if (text.isEmpty) {
      setState(() {
        _errorMessage = '목표 제목을 입력해주세요';
      });
      return;
    }

    setState(() {
      _goals.add(
        StudyGoal(
          id: DateTime.now().millisecondsSinceEpoch.toString(),
          title: text,
        ),
      );
      _controller.clear();
      _errorMessage = null;
    });
  }

  void _toggleGoalStatus(int index) {
    setState(() {
      _goals[index].isCompleted = !_goals[index].isCompleted;
    });
  }

  void _deleteGoal(int index) {
    setState(() {
      _goals.removeAt(index);
    });
  }

  @override;
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override;
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Study Goal 추가·완료 전환'),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            // 입력 및 추가 영역
            Row(
              crossAxisAlignment: CrossAlignment.start,
              children: [
                Expanded(
                  child: TextField(
                    key: const Key('goalInputField'),
                    controller: _controller,
                    decoration: InputDecoration(
                      hintText: '학습 목표를 입력하세요 (최대 30자)',
                      errorText: _errorMessage,
                      border: const OutlineInputBorder(),
                    ),
                    maxLength: 30,
                  ),
                ),
                const SizedBox(width: 8),
                ElevatedButton(
                  key: const Key('addGoalButton'),
                  onPressed: _addGoal,
                  style: ElevatedButton.styleFrom(
                    padding: const EdgeInsets.symmetric(
                      vertical: 20,
                      horizontal: 16,
                    ),
                  ),
                  child: const Text('추가'),
                ),
              ],
            ),
            const SizedBox(height: 16),
            // 목록 출력 영역
            Expanded(
              child: _goals.isEmpty
                  ? const Center(child: Text('등록된 학습 목표가 없습니다.'))
                  : ListView.builder(
                      itemCount: _goals.length,
                      itemBuilder: (context, index) {
                        final goal = _goals[index];
                        return Card(
                          margin: const EdgeInsets.symmetric(vertical: 4),
                          child: ListTile(
                            leading: Checkbox(
                              key: Key('checkbox_$index'),
                              value: goal.isCompleted,
                              onChanged: (_) => _toggleGoalStatus(index),
                            ),
                            title: Text(
                              goal.title,
                              style: TextStyle(
                                decoration: goal.isCompleted
                                    ? TextDecoration.lineThrough
                                    : TextDecoration.none,
                                color: goal.isCompleted
                                    ? Colors.grey
                                    : Colors.black,
                              ),
                            ),
                            trailing: IconButton(
                              icon: const Icon(Icons.delete, color: Colors.red),
                              onPressed: () => _deleteGoal(index),
                            ),
                          ),
                        );
                      },
                    ),
            ),
          ],
        ),
      ),
    );
  }
}
