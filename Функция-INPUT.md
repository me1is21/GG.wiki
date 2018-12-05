# Функция для ввода матрицы с клавиатуры
## На вход в функцию void передается размерность матрицы
### Ввод происходит через цикл в цикле
		
		char c = '\0';
		for (int i = 0; i < heig; i++)
		{
			for (int j = 0; j < wid; j++)
			{
				printf("%d %d элемент: ", i + 1, j + 1);
				printf("\n\nВведите %d %d элемент: ", i + 1, j + 1);
				int input = 0;
				while (scanf_s("%d%c", &input, &c, 1) != 2 || c != '\n')
				{
					system("cls");
					printf("\tВводите элементы по одному \n");
					printf("\n\nИзвините, вы ввели некорректные значения.");
					printf("\nПопробуйте ввести %d %d элемент снова: ", i + 1, j + 1);
					while (getchar() != '\n');
				}
				a[i][j] = input;
			}

		}
		system("cls");
		printf("\nВаша матрица: \n");
		for (int i = 0; i < heig; i++)
		{
			for (int j = 0; j < wid; j++)
			{
				printf("%d ", a[i][j]);
			}
			printf("\n");
		}
		