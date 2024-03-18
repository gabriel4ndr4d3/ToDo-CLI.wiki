## Criando

``` java

// Primeira forma
File file = new File("path");

// Segunda forma
File file = new File(dir, "file name");

```

## Lendo
``` java
public static String read(File file) {

	StringBuilder stringBuilder = new StringBuilder();

	try {

		InputStream inputStream = Files.newInputStream(file.toPath());
		InputStreamReader streamReader = new InputStreamReader(inputStream);
		BufferedReader bufferedReader = new BufferedReader(streamReader);

		String line = bufferedReader.readLine();

		while (line != null) {
			stringBuilder.append(line);
			stringBuilder.append('\n');
			line = bufferedReader.readLine();
		}

		bufferedReader.close();

	} catch (IOException e) {
		System.err.print(e.getMessage());
	}

	return stringBuilder.toString();
}
```

## Escrevendo

``` java
public static void write(File file, String text) {

	try {
		OutputStream outputStream = Files.newOutputStream(file.toPath());

		OutputStreamWriter outputStreamWriter = new OutputStreamWriter(outputStream);

		BufferedWriter bufferedWriter = new BufferedWriter(outputStreamWriter);

		bufferedWriter.write(text);

		bufferedWriter.close();

	} catch (IOException e) {
		System.err.print(e.getMessage());
	}
}
```