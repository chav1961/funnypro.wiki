Funny Prolog - простой интерпретатор языка Prolog. Синтаксис его практически полностью соответствует диалекту языка Prolog, описанному у **Братко**. Интерпретатор написан на языке Java, и может использоваться одним из двух способов:
* в качестве консольного приложения
* в качестве одного из скриптовых языков, доступных в среде Java

Для запуска интерпретатора в качестве консольного приложения достаточно запустить на выполнение файл funnypro-0.0.1-SNAPSHOT.jar :

    java -jar funnypro-0.0.1-SNAPSHOT.jar

После запуска можно вводить с консоли предикаты и запросы (и получать на них ответы :-) ).

Для использования интерпретатора из среды Java используются стандартные классы пакета javax.script. Приведу пример кода класса Application, который реализует консольное приложение:

    public class Application {
	public static void main(String[] args) throws ScriptException {
		try(final Reader	in = new InputStreamReader(System.in);
		    final Writer	out = new OutputStreamWriter(System.out); 
		    final Writer	err = new OutputStreamWriter(System.err)) {
			
		    final ScriptEngineManager 	factory = new ScriptEngineManager();
		    final ScriptEngine 		engine = factory.getEngineByName("FunnyProlog");

		    ((FunnyProEngine)engine).console(in,out,err);
		} catch (Exception exc) {
		    exc.printStackTrace();
		}
	}
    }

